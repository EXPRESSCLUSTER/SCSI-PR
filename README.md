# Exclusive control of shared-disk for HA cluster using SCSI-3 Persistent Reservation

ECX (EXPRESSCLUSTER X) does not use SCSI-PR (SCSI-3 Persistent Reservation) for exclusive control of shared disks.
ECX decides the surviving node by a tie-breaker and relies on the losing node to stop itself (self-fencing).
When the losing node is not dead but merely stalled (e.g. a paused VM), it cannot stop itself, and when it resumes it can write stale data to a disk the surviving node has already mounted.
Unless the cluster is configured with forced stop (BMC / hypervisor), nothing outside the stalled node prevents that I/O, and the data on the shared disk can be corrupted.
This document describes how ECX breaks consistency, how a general failover clustering solution prevents it by I/O fencing, and
how to introduce SCSI-PR into ECX as storage-level I/O fencing so that dual-active I/O cannot corrupt the shared disk.

ECX (EXPRESSCLUSTER X) は共有ディスクの排他制御に SCSI PR (SCSI-3 Persistent Reservation) を使用しない。
ECX はタイブレーカによって生残ノードを決定し、敗者ノードの停止は敗者ノード自身による自殺 (自己フェンシング) に依存している。
敗者ノードが「死んでいる」のではなく「停止 (遅延) しているだけ」の場合 (例: 一時停止した VM)、敗者ノードは自殺できず、再開後に、生残ノードが既にマウントしたディスクへ古いデータを書き込みうる。
強制停止 (BMC / ハイパーバイザ経由) を設定していない限り、停止していたノードの外側からこの I/O を止める仕組みは無く、共有ディスク上のデータが破損しうる。
この文書は「ECX が如何に一貫性を失うか」「同じ状況で一般的なフェイルオーバークラスタが I/O フェンシングによって如何にこれを防ぐか」そして「ECX にストレージレベルの I/O フェンシングとして SCSI PR を導入し、両系活性時の I/O による共有ディスクの破損を防ぐ方法」を述べる。

## An Ideal Case

Explain NP resolution by ECX in a 2-node shared disk type cluster with a typical and ideal configuration.

典型的・理想的な構成の 2ノード共有ディスク型クラスタ を用いて ECX における NP解決 を説明する。

Premise:
- `PM-A, B` are *physical machines*.

   物理マシンとして PM-A, B を用いる

- `SD` is a *shared disk*.

  共有ディスクとして "SD" を用いる

- `SW` is a *network switch*. It has an IP address which ECX uses as a Tie Breaker (Ping NP resource).

  Tie Breaker として Ping NP リソース にネットワークスイッチ "SW" のIPアドレスを用いる

- `G` is a *failover group* (a set of cluster resources).

  フェイルオーバーグループ (クラスタリソースの集合) として "G" を用いる


1. Each node periodically sends an HB (heartbeat) to all nodes (via ethernet).

   各ノードは 定期的に HB (heartbeat) を (ethernet 経由で) 全ノードに送信する。

   `G` is running on `PM-A`.

   FOG (failover group) "G" は PM-A で稼動している。

   ```
        G
   PM-A[o]-----[SW]-----[o]PM-B
        |                |
        +------[SD]------+
   ```

2. The network between `PM-A` and `SW` is disconnected.
   It enters an NP state (both nodes cannot communicate with each other).

   PM-A と スイッチ "SW" との間のネットワークが切断状態になる。
   つまり NP 状態 (両ノードがお互いに通信不能な状態) になる。

   ```
        G
   PM-A[o]--x--[SW]-----[o]PM-B
        |                |
        +------[SD]------+
   ```

3. `PM-A` stops receiving HB from `PM-B` and detects HBTO (heartbeat timeout) after the configured time has elapsed, and vice versa.

   PM-A (B) は PM-B (A) からの HB を受信しなくなり、設定時間経過後 HBTO (heartbeat timeout) を検知する。


4. As an NP resolution process, `PM-A` and `PM-B` send a ping to `SW`, then "survive if there is a reply" or "suicide if there is no reply".
   `PM-A` suicides and `PM-B` survives as the result.

   NP解決処理として、PM-A, PM-B は Tie Breaker となる スイッチ SW (の IP address) に ping を投げ、「反応が有れば生残」し、「反応が無ければ自殺」する。この結果 PM-A は自殺し、PM-B は生残する。

   ```

   PM-A[x]--x--[SW]-----[o]PM-B
        |                |
        +------[SD]------+
   ```

5. `PM-B` performs a failover (starts `G` on `PM-B`).

   PM-B はフェイルオーバを実行する (PM-B で FOG を起動させる)。

   ```
                         G
   PM-A[x]--x--[SW]-----[o]PM-B
        |                |
        +------[SD]------+
   ```

The failover group does not become active on both nodes at the same time, so both nodes never write to the shared disk while both believe they own it, and business operation continues via failover.

Note that this relies on the losing node (`PM-A`) being able to **stop itself promptly and reliably** (self-fencing).
The tie-breaker only decides *which* node survives; it does nothing to stop the I/O of the losing node.
Consistency is maintained only for failures in which the losing node is still able to execute its own suicide (fail-stop failures).
The next case shows a single failure where this premise does not hold.

両ノードで FOG が同時に起動状態となって、双方が「自分が所有者」と信じたまま共有ディスクへ書き込む状況は発生せず、また、FO により 業務も継続される。

ただし、これは敗者ノード (PM-A) が **速やかかつ確実に自殺できる** こと (自己フェンシング) を前提としている。
タイブレーカは「どちらが生残するか」を決めるだけで、敗者ノードの I/O を止めるものではない。
一貫性が保たれるのは「敗者ノードが自殺を実行できる状態にある障害 (fail-stop 障害)」に限られる。
次のケースは、障害が一箇所でありながらこの前提が成り立たない例である。


## An Inconvenient Case

The difference from "An Ideal Case" is the use of virtual machines `VM-A` and `VM-B` and the type of failure that occurs. Again, the configuration itself is typical.

「An Ideal Case」との違いは、サーバとして仮想マシン VM-A, B を用いることと 発生する障害の種類である。これもまた構成そのものは典型的と言える。

1. Each node periodically sends an HB (heartbeat) to all nodes (via ethernet).

   各ノードは 定期的に HB (heartbeat) を (ethernet 経由で) 全ノードに送信する。

   `G` is running on `VM-A`.

   ```
        G
   VM-A[o]-----[SW]-----[o]VM-B
        |                |
        +------[SD]------+
   ```


2. `VM-A` operation is **delayed** (HB transmission and I/O to the shared disk are temporarily stopped).
   This is not a network partition but a stall of the node itself. Typical causes are a VM stun during live migration or snapshot, CPU / memory overcommit on the host, and storage path failover.

   VM-A の動作が **遅延** する (HB送信、共有ディスクへの I/O が一時的に停止する)。
   これはネットワーク分断ではなく、ノード自体の停止である。典型的な原因として、ライブマイグレーションやスナップショット取得時の VM の stun、ホストの CPU / メモリの過剰割り当て、ストレージのパス切り替え等がある。

3. `VM-B` stops receiving HB from `VM-A` and detects HBTO (heartbeat timeout) after the configured time has elapsed.
   From HB alone, `VM-B` cannot tell whether `VM-A` is dead or merely slow.

   VM-B は VM-A の HB を受信しなくなり、設定時間経過後 HBTO (heartbeat timeout) を検知する。
   HB だけでは、VM-B は VM-A が「死んでいる」のか「遅いだけ」なのかを区別できない。

4. As an NP resolution process, `VM-B` sends a ping to `SW`, gets a reply, decides to survive, and executes failover (`VM-B` starts the failover group `G`).
   `VM-A` is stalled, so it can neither take part in the NP resolution nor commit suicide; nothing stops `VM-A` from the outside.

   **NP解決処理として** VM-B は tie-breaker となる IP address (上図の [SW]) に ping を投げ、反応が有り 生残 を決断、フェイルオーバを実行する (VM-B で FOG を起動させる)。
   VM-A は停止しているため NP解決にも自殺にも参加できず、また VM-A を外側から止めるものも無い。

   ```
        G                G
   VM-A[o]-----[SW]-----[o]VM-B
        |                |
        +------[SD]------+
   ```

5. The delay on `VM-A` recovers, HB transmission and I/O to `SD` resume, and `VM-B` receives HB from `VM-A` again.

   VM-A の遅延が治まる (HB送信、共有ディスクへの I/O が再開する)。VM-B は再び VM-A の HB を受信するようになる。

6. Both nodes detect that "the FOG running on the own node is also running on the other node." Following the common practice of prioritizing data protection over business continuity, both commit suicide (in this example; the exact action on dual-active detection depends on the ECX version and configuration), and business continuity is lost.

   両ノードとも「自ノードで稼働中の FOG が 相手ノードでも稼動している」ことに気付き (業務継続よりデータ保護を優先するというお題目に従い) 自殺し、業務停止となる (この例の場合。両系活性検知時の動作は ECX のバージョン・設定に依存する)。

   ```

   VM-A[x]-----[SW]-----[x]VM-B
        |                |
        +------[SD]------+
   ```


The failover group `G` becomes active on both nodes at step 4, and both nodes keep it active until they commit suicide at step 6.
The file systems on `SD` (e.g. ext4, XFS, NTFS) are not cluster file systems: each node trusts its own cached metadata and writes accordingly.
Corruption therefore does **not** require a long period of parallel I/O. A single write is enough:
right after resuming at step 5, before it even notices the dual-active state, `VM-A` can flush dirty pages or journal entries that it buffered before the stall, overwriting metadata that `VM-B` has already updated after mounting `SD`.
This makes the data on the shared disk inconsistent and unreliable.
Inspecting the shared disk with `fsck` or similar tools may find files that need repair, and it may also find nothing even though data is corrupted.
Even if the data can be read without error, the possibility of reading corrupted data cannot be ruled out.

In reality, it is almost impossible to know whether the data is reliable after a dual-active situation, and even if a file is recovered by `fsck` or similar, there is no guarantee that operation can be resumed with it.
In most cases, a restore from backup is required to bring the data back to a safe state, and the restore results in the loss of data updated since the last backup was taken (although manual roll-forward using client-side logs may recover data in some cases).

Virtual machines are used in this scenario because a stalled physical machine is more likely to be stopped by a hardware watchdog timer (e.g. IPMI watchdog), making the problem less likely to surface. A software watchdog (e.g. softdog) runs inside the OS and stalls together with it, whether on a physical machine or a VM. In a VM, the whole guest including its watchdog is paused, so the VM resumes and keeps running without being stopped.

The root cause is therefore not the delay itself, but that ECX relies only on the self-fencing of the losing node:
nothing outside the stalled node prevents its I/O from reaching the shared disk.
ECX does provide a forced stop feature (via BMC or hypervisor such as vCenter) that stops the losing node from the outside before failover. The problem above occurs when forced stop is not configured, when its path (BMC / hypervisor management) is unavailable, or when failover proceeds without confirming that the forced stop has completed. (Refer to the ECX manual of your version for the exact behavior of forced stop.)


4番で、両ノード共 FOG が起動状態となり、6番で自殺するまでその状態が続く。
共有ディスク上のファイルシステム (ext4, XFS, NTFS 等) はクラスタファイルシステムではなく、各ノードは自ノードのキャッシュ上のメタデータを正として書き込みを行う。
このため、破損には長時間の並行 I/O は **必要ない**。1回の書き込みで十分である。
5番で再開した直後、両系活性に気付くよりも前に、VM-A は停止前にバッファしていたダーティページやジャーナルを書き出しうる。これにより、VM-B が共有ディスクをマウントした後に更新したメタデータが上書きされる。
これによって 共有ディスクの領域 (ドライブ・パーティション等) 上のデータ (ファイル・ディレクトリ等) は一貫性を失い、そこに保存されていたデータは「信頼できない状態」となる (fsck 等で検査すれば 要修正なファイルが見つかることもあるが、データが破損していても何も見つからないこともある)。
たとえ ファイルがエラー無く読み込めたとしても、読み込んだデータが「化けている」可能性は排除できない。

現実には、更新されてしまったのか否かを後から調査・検証することは困難で、たとえ fsck でファイルが復旧されたとしても そのファイルを用いて業務を再開できる保障は無い。
殆どの場合は テープバックアップ等からのリストアによって 安全な状態に戻すことになり、また、このリストアによって「バックアップが取得された以降に更新されたデータ」を失うことになる (クライアントのログを使用した手動ロールフォワードによってデータを回復するケースの存在も否定はできないが)。

尚、仮想マシンを使用したのは「物理マシンの場合、停止した PM-A はハードウェア watchdog timer (IPMI watchdog 等) によって停止されることが多く、問題が顕在化しにくいから」である。ソフトウェア watchdog (softdog 等) は OS 内で動作するため、物理マシン・仮想マシンを問わず OS 諸共に停止する。仮想マシンではゲスト全体が watchdog 諸共に一時停止するため、停止に至らないまま再開・稼働を続ける状況が起こりやすい。

すなわち、根本原因は遅延そのものではなく、ECX が敗者ノードの自己フェンシングのみに依存しており、停止していたノードの I/O が共有ディスクへ届くことを外側から防ぐものが無い点にある。
ECX には、フェイルオーバ前に敗者ノードを外側から停止させる強制停止機能 (BMC や vCenter 等のハイパーバイザ経由) がある。上記の問題は、強制停止を設定していない場合、強制停止の経路 (BMC / ハイパーバイザ管理系) が利用できない場合、または強制停止の完了を確認せずにフェイルオーバが進む場合に発生する (強制停止の正確な挙動はお使いのバージョンの ECX マニュアルを参照のこと)。

## How general failover cluster software avoids the inconvenience

General failover cluster software avoids this by **I/O fencing**: before taking over, the surviving node makes sure the other node can no longer write to the shared disk.
There are two common kinds of I/O fencing:
- STONITH (power fencing): the surviving node forcibly powers off / resets the other node via BMC, a PDU or the hypervisor API (common in Pacemaker).
- Storage fencing with SCSI-PR: the surviving node removes the other node's registration on the disk, and the storage rejects the other node's I/O (e.g. Windows Server Failover Clustering, Pacemaker `fence_scsi`).

The following describes the SCSI-PR approach.

一般的なフェイルオーバクラスタソフトは **I/O フェンシング** によってこれを回避する。すなわち、生残ノードは引き継ぎの前に、相手ノードがもう共有ディスクへ書き込めないことを確実にする。
I/O フェンシングには主に次の 2 種類がある。
- STONITH (電源フェンシング): 生残ノードが BMC、PDU、ハイパーバイザ API 等を介して相手ノードを強制的に電源断 / リセットする (Pacemaker で一般的)。
- SCSI PR によるストレージフェンシング: 生残ノードがディスク上の相手ノードの登録を削除し、ストレージが相手ノードの I/O を拒否する (例: Windows Server Failover Clustering、Pacemaker の `fence_scsi`)。

以下では SCSI PR による方式を述べる。

Use the same configuration as [An Inconvenient Case](#an-inconvenient-case).

「An Inconvenient Case」と同じ構成を用いる。

1. Each node periodically sends an HB (heartbeat) to all nodes (via ethernet).

   各ノードは 定期的に HB (heartbeat) を (ethernet 経由で) 全ノードに送信する。

   `G` is running on `VM-A`.

   FOG "G" は VM-A で稼動している。

   ```
        G
   VM-A[o]-----[SW]-----[o]VM-B
        |                |
        +------[SD]------+
   ```

2. `VM-A` operation is **delayed** (HB transmission and I/O to the shared disk are temporarily stopped).

   VM-A の動作が **遅延** する (HB送信、共有ディスクへの I/O が一時的停止する)。

3. `VM-B` stops receiving HB from `VM-A` and detects HBTO (heartbeat timeout) after the configured time has elapsed.

   VM-B は VM-A の HB を受信しなくなり、設定時間経過後 HBTO (heartbeat timeout) を検知する。

4. As **I/O fencing** (not as an NP resolution process), `VM-B` obtains exclusive access to `SD` using SCSI-PR (SCSI-3 Persistent Reservation): it preempts `VM-A`'s registration (PERSISTENT RESERVE OUT with PREEMPT) and holds the reservation. `VM-A` loses access to `SD` as a result.
   This is enforced by the storage, so it works even though `VM-A` is stalled and cannot take any action.

   **I/O フェンシングとして** (NP解決処理としてではなく) VM-B は SCSI PR (SCSI-3 Persistent Reservation) を用いて、共有ディスクの排他的アクセスを獲得する。すなわち VM-A の登録を PREEMPT (PERSISTENT RESERVE OUT の PREEMPT) し、Reservation を保持する。その結果 VM-A は共有ディスクへのアクセスを失う。
   これはストレージ側で強制されるため、VM-A が停止していて何もできない状態でも有効である。

5. `VM-B`, having obtained exclusive access to `SD`, performs a failover (starts failover group `G` on `VM-B`).

   共有ディスクへの排他的アクセスを獲得した VM-B はフェイルオーバを実行する (VM-B で FOG を起動させる)。

   ```
        G                G
   VM-A[o]-----[SW]-----[o]VM-B
        |                |
        +------[SD]------+
   ```

6. `VM-A`'s delay recovers and it resumes HB transmission and I/O to `SD`, but the storage rejects the I/O with RESERVATION CONFLICT because `VM-A` has lost access.
   `VM-A` detects the conflict and stops its resources (or itself).
   The stale writes that would break data consistency never reach `SD`, and business continuity is maintained.
   (What is protected is the consistency of `SD`. Updates that `VM-A` had not yet written to `SD` before the stall are lost, just as with any node failure.)

   VM-A は遅延が治まり、HB送信、共有ディスクへの I/O を再開するも、共有ディスクへのアクセスを失っているため、ストレージは I/O を RESERVATION CONFLICT で拒否する。
   VM-A はこれを検知してリソース (あるいは自ノード) を停止する。
   一貫性を崩す古いデータの書き込みは共有ディスクに届かず、業務継続が達成される。
   (保護されるのは共有ディスクの一貫性である。停止前に VM-A が共有ディスクへ書き込んでいなかった更新は、通常のノード障害と同様に失われる。)

   ```
                         G
   VM-A[o]-----[SW]-----[o]VM-B
        |                |
        +------[SD]------+
   ```

By not using SCSI-PR, ECX works with a wide variety of storage, including storage that does not support SCSI-PR. This made ECX unique, but it leaves the shared disk without storage-level protection.
ECX has strengthened consistency over successive releases, for example with forced stop (power fencing via BMC / hypervisor). Forced stop, however, depends on a management path outside the storage, and it does not help when that path is not configured or not available.
SCSI-PR is enforced by the storage itself, so it still makes sense to use it, as other HA clustering software does, to achieve both consistency and availability.
Therefore, the following describes how to utilize SCSI-PR in ECX.

**Prerequisite:** SCSI-3 PR commands must reach the actual storage from the guest OS. In virtual environments, ordinary virtual disks (e.g. a plain VMDK or VHDX) do not pass PR through. You need a configuration that supports PR, such as VMware RDM in physical compatibility mode or clustered VMDK, Hyper-V shared VHDX, or iSCSI / FC connected directly from the guest. Check that your storage and hypervisor support SCSI-3 PR before using the approach below.

ECX は SCSI-PR を使わないことで、SCSI-PR に対応しないストレージを含む多様なストレージへの適合性を獲得した。この点が ECX をユニークな存在にしているが、その代わり共有ディスクはストレージレベルで保護されていない。

ECX は強制停止 (BMC / ハイパーバイザ経由の電源フェンシング) など逐次機能強化を行い、一貫性を強化している。しかし強制停止はストレージ外部の管理系の経路に依存しており、それが設定されていない場合や利用できない場合には役に立たない。
SCSI-PR はストレージ自身によって強制されるため、一貫性と可用性を両立させるために、他のHAクラスタソフトと同様に SCSI-PR を使うことはそれでも理に適っている。
そこで、以下では ECX で SCSI-PR を活用する方法を述べる。

**前提条件:** SCSI-3 PR のコマンドがゲスト OS から実際のストレージまで届く必要がある。仮想環境では、通常の仮想ディスク (素の VMDK や VHDX 等) は PR を透過しない。VMware の物理互換モード RDM や clustered VMDK、Hyper-V の共有 VHDX、ゲストから直接接続した iSCSI / FC 等、PR に対応した構成が必要である。以下の方式を用いる前に、ストレージとハイパーバイザが SCSI-3 PR に対応していることを確認すること。


## Avoiding the Inconvenience in ECX

Use the `sg_persist` command from the `sg3_utils` package and do the following to get the same functionality as a typical failover cluster.

sg3_utils パッケージの sg_persist コマンドを使用し、以下を行うことで、一般的なフェイルオーバー型クラスタと同じ状況が得られる。

> **⚠ Reservation type inconsistency — confirm before using in production.**
> The Linux scripts below (`attacker.sh`, `defender.sh`) use reservation type `3` (Exclusive Access).
> The Windows scripts (`attacker.ps1`, `defender.ps1`, see [Windows Setup.md](Windows%20Setup.md)) use
> type `1` (Write Exclusive) instead. [APPENDIX.md](APPENDIX.md) separately lists types `5` and `6` as
> "commonly used," and also notes that type `3` caused active-node I/O failures in past testing.
> There is no consensus on which is best. If you're setting this up, verify which type is appropriate 
> for your storage and configuration rather than assuming the value shown in any single file here
> is authoritative.

- Add a custom monitor resource, set its monitoring timing to `active`, and run SCSI-PR as a defender node where the FOG (failover group) is running.
  `defender.sh` is a sample script called by the custom monitor resource, genw.sh.

  カスタムモニタリソース を追加、活性時監視に設定し、自ノードで FOG が稼動したら SCSI PR を防御ノードとして実行する。(同梱の defender.sh はカスタムモニタリソースに登録するスクリプト genw.sh のサンプル)

- Add an exec resource to the FOG and run SCSI-PR as an attacker node while the FOG is starting.
  `attacker.sh` is a sample script called by start.sh in the exec resource.

   FOG に exec リソース を追加し、FOG 起動時に SCSI PR を攻撃ノードとして実行する。(同梱の attacker.sh は execリソースに登録するスクリプト start.sh のサンプル)

  > **Note:** No `genw.sh` or `start.sh` wrappers exist in this repo's `Linux Scripts/` folder to call `attacker.sh` and `defender.sh`. The Windows side has `genw.bat`/`start. bat` wrapper scripts which call `defender.ps1`/`attacker.ps1`.
  
- Set the SD (shared disk) resource to depend on the exec resource above.

  FOG の SDリソース (共有ディスク) を上記 exec リソース に依存するよう設定する。

With this configuration, the structure of "reservation retention (defender) by node1, which is the active node" and "reservation acquisition (attacker) by node2, which is the standby node" is enabled for the NP situation.

これにより、NP状態において「現用系であった node1 による Reservation 保持 (防御)」と「待機系であった node2 による Reservation 獲得(攻撃)」という構造が得られる。

> **Note:** The sample scripts do not use PREEMPT as described in [How general failover cluster software avoids the inconvenience](#how-general-failover-cluster-software-avoids-the-inconvenience).
> Instead, the attacker repeatedly CLEARs all registrations, registers its own key, waits, and then RESERVEs, while the defender re-registers and re-reserves at a shorter interval (see [APPENDIX.md](APPENDIX.md)).
> The defender wins this race as long as it is running; a stalled defender loses its registration and reservation, so its I/O is rejected.
> Between the attacker's CLEAR and the next RESERVE, no reservation is held at all.
>
> **注:** サンプルスクリプトは「How general failover cluster software avoids the inconvenience」で述べた PREEMPT を用いていない。
> 代わりに、攻撃側は全登録の CLEAR → 自キーの登録 → 待機 → RESERVE を繰り返し、防御側はより短い間隔で登録と RESERVE をやり直す ([APPENDIX.md](APPENDIX.md) 参照)。
> 防御側が動作している限り防御側がこの競争に勝ち、停止した防御側は登録と Reservation を失うため、その I/O は拒否される。
> 攻撃側の CLEAR から次の RESERVE までの間は、Reservation が一切保持されていない。

### Setup steps for Linux

**Prerequisites**:
- Two Linux servers connected to a shared disk, with EXPRESSCLUSTER X configured for shared-disk use.
- The `sg3_utils` package installed on both servers, providing the `sg_persist` command.

**Setup**
- On Cluster WebUI, go to [Config mode]

- Create a cluster
	- Add Group and name it [failover1]

- [ADD resource] at the right side of [failover1]
	- select [EXEC resource] as [Type] > input [exec-scsipr-attacker] as [Name] > [Next]
	- uncheck [Follow the default dependency] > [Next]
	- input [0] times as [Failover Threshold] > select [Stop group] as [Final Action] of [Recovery Operation at Activation Failure Detection] > [Next]
	- select [Start Script] > [Replace] > select [[attacker.sh](Linux%20Scripts/attacker.sh)] > [Open] > [Edit] > edit the parameter in the script
	- set the `dev` parameter to specify where the SD resource is located. For example, if the data partition is `/dev/sdc1`, specify its whole device `/dev/sdc`.

				dev=/dev/sdc

	- [Tuning] > [Maintenance] > input [/opt/nec/clusterpro/log/exec-scsipr-attacker.log] as [Log Output Path] > check [Rotate Log] > [OK] > [Finish]

- [ADD resource] at the right side of [failover1]
	- select [Disk resource] as [Type] > input [disk1] as [Name] > [Next]
	- uncheck [Follow the default dependency] > select [exec-scsipr-attacker] > [Add] > [Next]
	- [Next]
	- (This is just a sample) select [disk] as [Disk Type] > select [ext3] as [File System] > select [/dev/sdc2] as [Device Name] > input [/mnt] as [Mount Point] > [Finish]

- [Add monitor resource] at the right side of [Monitors]
	- select [Custom monitor] as [Type] > input [genw-scsipr-defender] as [Name] > [Next]

	- select [Active] as [Monitor Timing] > [Browse] > select [disk1] > [OK] > [Next]

	- [Replace] > select [[defender.sh](Linux%20Scripts/defender.sh)] > [Open] > [Edit] > edit the parameter in the script
	- set the `dev` parameter to specify where the SD resource is located. For example, if the data partition is `/dev/sdc1`, specify its whole device `/dev/sdc`.

				dev=/dev/sdc

	- select [Asynchronous] as [Monitor Type] > input [/opt/nec/clusterpro/log/genw-scsipr-defender.log] as [Log Output Path] > check [Rotate Log] > [Next]
	- select [Execute only the final action] > [Browse] > select [failover1] > [OK] > select [Stop group] as [Final Action] > [Finish]

- [Apply the Configuration File]

### Setup steps for Windows

See [Windows Setup.md](Windows%20Setup.md).

----
## Revision History
2022.06.16 [Miyamoto Kazuyuki](mailto:kazuyuki@nec.com) — 2nd issue    
2020.03.03 [Miyamoto Kazuyuki](mailto:kazuyuki@nec.com) — 1st issue
