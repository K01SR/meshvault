# MeshVault – AI-Powered Intelligent Storage Network

**Proposed track · Open Innovation** | **Status · Project concept and architecture**

This README describes the intended product, engineering design and validation plan. Features and measurements below are proposed unless explicitly identified otherwise.

MeshVault is an AI-powered, mobile-first cybersecurity solution designed to turn spare smartphones and other compatible devices into a private, peer-to-peer storage network. Individuals, students and small teams could put unused storage to work before paying for a larger cloud plan or buying dedicated hardware.

The owner’s Android phone runs the network. It pairs trusted devices, encrypts files, distributes encrypted fragments and verifies restored files. Its **Intelligent Node Advisor** uses on-device AI to predict which devices are likely to stay connected long enough to complete a transfer. **SmartRouter** uses those predictions to decide where each fragment goes.

> **If two phones have room for your file, which one can you count on to finish saving it?**

## Project links

| Resource | Link |
| --- | --- |
| Team Notion page | [TEAM TRYAM](https://cliff-truffle-d71.notion.site/TEAM-TRYAM-3d1de198fb448055a807e482b563c5ba) |
| Project website by Harsh | [MeshVault website](https://harsh854-22.github.io/MeshVault/) |
| YouTube video | [MeshVault Video](https://youtu.be/vBrqL0y4Bd4) |

## The problem

A student film crew needs to save a 2 GB recording before the next shoot. One spare phone has 80 GB free, but its battery is low and its Wi-Fi keeps dropping. Another has only 12 GB available, yet it is charging and has held a steady connection all afternoon.

Choosing by free space alone favours the first phone. MeshVault could recommend the second, explain why and start a second copy on another trusted device when conditions allow. The crew can see whether the recording is recoverable before deciding what to delete.

## How it works

1. **Pair.** On a spare phone, the owner enables hosting and chooses a storage limit. They scan its QR code with their main phone and confirm the pairing on both devices.
2. **Choose.** The owner selects a file. MeshVault shows eligible devices, the recommended destination and the reason for the recommendation.
3. **Protect.** The main phone encrypts the file locally and divides the encrypted stream into fragments. Only encrypted fragments leave the phone.
4. **Distribute.** SmartRouter sends fragments directly to paired hosts over Wi-Fi. It records confirmed writes and retries unfinished transfers on another eligible host if a connection drops.
5. **Restore.** The main phone locates the fragments, checks their integrity, reassembles the encrypted stream and authenticates it during decryption. It verifies the restored file against the original before reporting success.

## Proposed system architecture

The first prototype uses one Android controller and two Android storage hosts on the same Wi-Fi network. The controller keeps the file index and makes every placement decision locally. This design requires no central storage server or cloud AI service.

```mermaid
flowchart TD
    subgraph Phone["Owner's Android phone"]
        Signals["Host status and history"] --> AI["Intelligent Node Advisor"]
        Pair["QR pairing and quotas"] --> Policy["Eligible devices"]
        File["Selected file"] --> Crypto["Encrypt and fragment"]
        AI -->|Predictions| Router["SmartRouter"]
        Policy --> Router
        Crypto --> Router
        Router -->|Placement plan| Transfer["Peer transfers and local index"]
        Transfer -->|Retrieved fragments| Restore["Verify and decrypt"]
    end

    subgraph Network["Paired storage devices on local Wi-Fi"]
        A["Desk phone"]
        B["Spare phone"]
    end

    Transfer <-->|Encrypted fragments| Network

    classDef intelligence fill:#d9f5ed,stroke:#16816a,color:#113d38
    classDef devices fill:#e2edff,stroke:#4873ac,color:#1f3d65
    classDef phone fill:#f1f5f9,stroke:#718399,color:#20354a
    class Signals,Pair,File,Crypto,Policy,Transfer,Restore phone
    class AI,Router intelligence
    class A,B devices
    style Phone fill:#f8fafc,stroke:#94a3b8,color:#22334a
    style Network fill:#eff6ff,stroke:#7196c9,color:#1f3d65
```

The diagram shows two paths. Device status informs the advisor. File contents pass through encryption and recovery on the owner’s phone. The model never needs to inspect photos, documents or videos.

### Technology choices

| Component | Proposed approach | Responsibility |
| --- | --- | --- |
| Android app | Kotlin and Jetpack Compose | Pairing, storage limits, recommendations and recovery status |
| Intelligent Node Advisor | Lightweight logistic regression model evaluated on Android | Estimate the probability that a host completes a transfer without interruption |
| SmartRouter | Local placement and retry logic | Enforce permissions, rank eligible hosts and keep copies on separate devices |
| Peer connections | QR pairing and mutually authenticated connections over local Wi-Fi | Verify device identity and exchange status, encrypted fragments and confirmations |
| File protection | [Streaming authenticated encryption](https://developers.google.com/tink/streaming-aead) with AES-256-GCM and [Android Keystore](https://developer.android.com/privacy-and-security/keystore) | Protect file contents and the local key used to wrap each file key |
| File index | Protected local database | Track fragment order, locations, fingerprints and outstanding copies |

## How the Intelligent Node Advisor makes a decision

The model predicts **whether a particular host will finish the next transfer without disconnecting**. A phone may be suitable for a small document and a poor choice for a long video upload.

| Signal | What it tells the advisor |
| --- | --- |
| Battery level and charging state | Whether the device may run out of power during the transfer |
| Free space and remaining storage allowance | How much room the host would have left after accepting the data |
| Temperature or thermal status, when available | Whether the device is under thermal stress |
| Wi-Fi stability and recent throughput | How long the transfer may take and how often the link has dropped |
| Historical availability and transfer outcomes | How consistently the host has completed similar transfers |

We plan to collect controlled test transfers and label each as completed or interrupted. The model will learn from conditions observed **before** each transfer. For unfamiliar devices or missing readings, the app will flag limited evidence and use conservative checks until it has enough history.

SmartRouter first excludes unpaired, unreachable or over-quota hosts. The advisor ranks the remaining candidates. A prediction can influence placement, but only the owner can grant access.

> **Example recommendation**
>
> Save to Desk Phone first. It’s charging, has 12 GB available and has held a steady connection. We’ll retry the second copy when Spare Phone reconnects.

## Privacy, availability and recovery

The main phone keeps filenames, file keys and the map of fragment locations. Hosts receive opaque fragment identifiers and encrypted data. They can still observe transfer timing and approximate sizes. The prototype would keep device history local and let owners revoke a host’s access to future transfers.

For the first prototype, we propose **two copies of each encrypted fragment on different hosts**. This makes recovery easy to demonstrate and costs roughly twice the file size in total storage. With two hosts, the advisor decides where to finish the first copy and when to retry the second.

| What the app shows | What it means for the owner |
| --- | --- |
| **Saving** | The first copy is incomplete. Keep the source file until MeshVault verifies a complete copy. |
| **Protected** | Both hosts are reachable and have confirmed every fragment. Either host can supply the file if the other disconnects. |
| **Reduced protection** | At least one verified copy of every fragment is reachable, but a second copy is missing or offline. MeshVault will retry when another host is available. |
| **Restore unavailable** | A required fragment has no reachable valid copy. The app identifies which host needs to reconnect. |

The controller also needs its file keys and index to restore data. Losing the controller could make every copy unreadable. Secure key and index recovery must be addressed before anyone relies on MeshVault as their only backup.

## Prototype and live demonstration

We’ll use a synthetic video and paired test devices. If shortlisted for the final, we’ll build and demonstrate the controller on the iQOO 16, with AI inference, encryption, routing and recovery running on the handset.

1. Show two hosts and explain why the advisor prefers the one with less free space.
2. Disconnect the selected host mid-transfer. Use the original file to send every fragment missing from the other host. Keep the status at **Saving** until that host has a complete copy, then show **Reduced protection**.
3. Reconnect the first host, complete the second copy and show **Protected**.
4. Take one host offline, restore the video from the other and compare the original and restored SHA-256 fingerprints.

### How we will measure success

| Question | Test |
| --- | --- |
| Does AI improve placement? | Compare first-copy completion time, interruption rate and retries against choosing the host with the most free space. Use the same network conditions and sessions held out of training. |
| Can the owner recover the file? | Verify matching fingerprints with one host offline. Corrupt a test fragment and check that the app rejects it and retrieves a valid copy. |
| Is it practical on a phone? | Measure inference latency, battery use, memory, CPU load and thermal behaviour during repeated transfers. |
| Are the owner’s choices respected? | Confirm that unpaired devices and hosts with insufficient quota receive no fragments. |

These are planned tests. We have no benchmark results for the proposed advisor yet.

## Impact and roadmap

The first users are people who already own spare devices. Students could store project footage, families could reuse older phones for photo storage, and small teams could pool capacity without buying a dedicated server. Savings will depend on usable capacity, power consumption and how often the devices remain available.

- **Competition prototype** — Private pairing, on-device prediction, encrypted transfer, two-host recovery and a measurable comparison with capacity-based routing.
- **Next milestone** — Owner-controlled key recovery, migration to a replacement phone and support for additional compatible hosts.
- **Longer term** — A free personal edition and an optional team plan with shared storage policies, device administration and recovery reports.

## Detailed product requirements

### People and responsibilities

The **vault owner** selects files, approves hosts, holds the decryption keys and chooses the desired protection level. The **host owner** grants a storage allowance and can pause hosting. One person may fill both roles, but agreeing to host encrypted fragments does not grant permission to open them.

A **controller** is the Android device managing a particular vault. A **host** is a device running the compatible storage component. A phone may manage its own vault and host someone else’s encrypted fragments, with separate permissions and quotas. The first release has one controller per vault to avoid conflicting edits from multiple controllers.

Compatibility means the device can run the host software, authenticate connections, maintain its allocated storage and answer health checks. Broader device support requires a compatible host application. MeshVault cannot treat any device connected to Wi-Fi as storage automatically.

### Core requirements

| Area | Required behaviour |
| --- | --- |
| Ownership | A device must be explicitly paired before receiving vault data. |
| Capacity | Concurrent uploads must respect reservations, committed usage and the host’s free-space reserve. |
| Confidentiality | File contents must be encrypted before network transmission. |
| Integrity | A modified fragment must fail verification. A successful restore must authenticate the recovered file. |
| Placement | Recommendations must respect ownership, capacity, connectivity and distinct-device placement constraints. |
| Recovery | The dashboard must state whether the desired number of copies is confirmed and reachable. |
| Transparency | The owner must see why a host was recommended, excluded or paused. |
| Interruption | A lost connection must preserve confirmed progress and report remaining work. |
| Resource control | Hosts must expose pause controls and honour agreed battery, storage and network policies. |

## Application structure and component boundaries

The Android app would separate presentation, product decisions and access to storage or network services. This lets the team test routing decisions without a live phone network and replace a model without changing the encryption workflow.

| Component | Owns | Produces |
| --- | --- | --- |
| Device manager | Pairing, identity pins, revocation and host policies | An approved-device list |
| Telemetry collector | Timestamped host readings and local connection observations | A recent health snapshot |
| Advisor | Feature preparation, model version and inference | A transfer-success estimate and evidence quality |
| SmartRouter | Eligibility, copy placement, reservations and retry decisions | A placement plan constrained by owner policy |
| Transfer manager | Upload sessions, confirmations, retry budgets and cancellation | Durable transfer progress |
| Encryption engine | Streaming encryption, decryption and file-key wrapping | Authenticated ciphertext and wrapped keys |
| Manifest store | File versions, fragment locations and integrity records | A recoverable local file index |
| Recovery manager | Replica selection, validation and repair | A verified restored file or an explicit missing-fragment report |
| Host service | Approved writes, reads, quotas and local cleanup | Stored ciphertext and authenticated responses |

The advisor has no authority to pair devices, export keys or delete source files. The host service accepts operations only from an authorised controller. The transfer manager records a copy after the host confirms a completed write, rather than when the network send finishes.

## Pairing and trust lifecycle

### Pairing a new host

1. The host generates a device identity and displays a short-lived QR invitation containing its public identity fingerprint, a local endpoint and a one-time pairing token.
2. The controller scans the invitation and establishes an authenticated connection bound to that identity. Being on the same Wi-Fi network alone establishes no trust.
3. Both devices show the requested relationship and ask for confirmation. The host owner chooses a quota and hosting policy.
4. After approval, the invitation expires and each device records the paired identity. Future connections must prove possession of the corresponding private key.
5. Moving to a different IP address updates the endpoint after identity verification. An IP address does not become the device’s identity.

The invitation is pairing material and must not contain file keys. Reusing an expired invitation or connecting with a different identity should require a new approval.

### Removing a host

Removing a host stops new writes and removes its authority for future sessions. Before removal, the controller shows whether other hosts hold enough copies. If the host is online, the controller can request deletion of its fragments and record the response.

A remote deletion response cannot prove that the host retained no copy. Revocation also cannot undo information already seen by a compromised endpoint. For this reason, hosts receive encrypted payloads and never receive the file’s decryption key.

## Intelligent Node Advisor design

### Prediction task and horizon

The first model estimates the probability of completing a proposed transfer under the current conditions. Inputs include expected bytes, recent throughput and device history. Larger transfers imply longer exposure to disconnections. The model does not claim to predict indefinite storage durability or future hardware failure.

Longer-term availability prediction would be a separate model and evaluation task. The prototype should not use a transfer-success score as evidence that a phone will remain online next week.

### Data collection and preparation

Each test session would record the host’s state before a transfer begins, the estimated payload size, the observed connection conditions, the model version and the eventual outcome. Completion time and retry count become evaluation results. They must not appear in that same transfer’s input features because they are unknown when the decision is made.

The team would collect both ordinary sessions and controlled interruptions. Network loss, low battery, app termination, quota exhaustion and user cancellation need separate reason labels. User cancellation should not automatically teach the model that the host is unreliable.

A missing temperature reading stays marked as unavailable. It must not silently become a temperature of zero. Historical rates use a defined lookback window, timestamp and sample count. Older readings lose influence, and stale hosts are checked again before routing.

### Initial model and evolution

Logistic regression is the proposed first model because the feature vector is small and its behaviour can be inspected. Training would happen on a development machine using permitted tools. The Android app would run the learned model locally. Training on every phone and automatic personalisation are later experiments.

A decision tree could be evaluated on the same held-out sessions if the first model misses useful interactions. Model choice would follow measured transfer outcomes and handset overhead. An LLM is unnecessary for the initial tabular prediction task.

A model probability and the amount of evidence supporting it are different things. The UI should report limited history for an unfamiliar host even when the model returns a high probability. No numerical confidence promise should be invented from the model output alone.

### Explanations

Explanations should use observed evidence and the model’s supported feature contributions. “Charging with a steady connection” is useful when those facts were observed. “This phone will never disconnect” is an unsupported claim. Rules that exclude a host, such as an exceeded quota, should appear separately from the model’s ranking explanation.

### Evaluation against simpler choices

The evaluation would include largest-available-capacity placement, round-robin placement and a simple battery-and-connectivity rule. Split training and evaluation by session and time, and hold out devices when the dataset permits. Adjacent readings from one transfer must not be scattered across training and test sets.

Report scenario counts, success rates, first-copy completion time, retries and wasted bytes. Compare predicted probabilities with actual completion rates to assess calibration. Include stable networks, unfamiliar hosts, weak Wi-Fi and recovery after a pause. AI remains a hypothesis until it improves the relevant outcomes on these tests.

## SmartRouter placement policy

The router makes decisions in the following order.

1. Read the owner’s storage mode, desired copy count and host restrictions.
2. Exclude unpaired identities, stale or unreachable hosts, paused services and hosts outside their allowed operating policy.
3. Ask hosts to reserve enough space. Account for existing reservations and a free-space margin.
4. Obtain predictions for the intended transfer size using fresh status data.
5. Choose eligible destinations while keeping copies of the same fragment on different physical devices.
6. Start a bounded number of transfers and record durable confirmations.
7. Reconsider placement after a connection failure or meaningful health change. Use a retry limit and delay to avoid repeatedly switching between unstable hosts.

For a 2 GB file with two complete copies, the network needs roughly 4 GB plus encryption and metadata overhead. Capacity advertised by a host is a hint until reservation succeeds. If only one host can accept the file, the app should offer a clearly labelled single-copy save or wait for another host, according to owner policy.

Two separate phones on one Wi-Fi network can still share a failure cause. Router loss, a power cut or theft from the same room can make both unavailable. Distinct devices improve protection against a device outage but do not establish independence from every failure.

## File format and transfer lifecycle

### Encryption and fragmentation order

For this proposed version, the controller encrypts a file as an authenticated stream, then divides that ciphertext into transferable fragments. This order keeps plaintext out of the network and lets hosts treat every payload as opaque bytes. Transport fragment boundaries and cryptographic segment boundaries may differ.

The implementation should use an established streaming encryption library. It must retain the stream header and verify the complete stream, including the final segment. Reordering, truncating or substituting data must never produce a reported successful restore. The proposed design follows the segmented-file approach described in [Tink’s streaming AEAD documentation](https://developers.google.com/tink/streaming-aead).

### Upload sequence

```mermaid
sequenceDiagram
    actor Owner
    participant App as Android controller
    participant Advisor
    participant Router as SmartRouter
    participant Host as Paired storage host
    Owner->>App: Select file and protection policy
    App->>Host: Request fresh status
    Host-->>App: Quota and device health
    App->>Advisor: Evaluate transfer candidates
    Advisor-->>Router: Predictions and evidence quality
    Router->>Host: Reserve storage
    Host-->>Router: Reservation accepted
    App->>App: Encrypt and prepare fragments
    App->>Host: Send authenticated upload session
    Host->>Host: Verify payload and commit write
    Host-->>App: Confirm stored fragment
    App->>App: Record confirmed location
    App-->>Owner: Show achieved protection level
```

### Durable writes and retries

The host receives each fragment into a temporary record, checks its expected length and fingerprint, commits it to local storage, then confirms success. If it crashes before commitment, the controller treats the fragment as incomplete. Repeating a request with the same upload and fragment identifiers must not allocate a second copy accidentally.

On reconnection, the controller asks which fragments were committed and sends the rest. Unfinished reservations and temporary data expire under a documented cleanup policy. Deleting an unconfirmed fragment must not delete another vault’s data.

### Source file retention

The app never automatically deletes the selected source file after sending bytes. It reports when the configured protection level is achieved. If the owner removes the source before the first complete encrypted copy is confirmed, a later retry may be impossible.

## Metadata and key management

| Record | Main contents | Location |
| --- | --- | --- |
| Vault | Owner identity, policy and format version | Controller |
| Paired device | Public identity, endpoint, quota and trust status | Controller and corresponding host |
| File version | Opaque ID, name, size, stream format and wrapped file key | Protected controller index |
| Fragment | Ciphertext position, length and expected fingerprint | Controller index |
| Replica | Host identity, confirmation time and latest verification state | Controller index |
| Transfer | Reservation, pending fragments and retry state | Controller and participating host |
| Telemetry sample | Timestamp, available readings and observation source | Local history with bounded retention |

The controller would wrap file keys with a local wrapping key protected by Android Keystore. Hardware protection depends on the device and must be checked. Keystore protection reduces key extraction risk but cannot make an actively compromised unlocked controller safe. These boundaries follow the [Android Keystore guidance](https://developer.android.com/privacy-and-security/keystore).

A file fingerprint in the owner’s protected index checks the restored content. A ciphertext fingerprint checks a transferred fragment. Neither a hash received from an untrusted peer nor a successful network response is sufficient evidence by itself. Expected values must come from the owner’s authenticated records.

### Controller replacement

A future recovery package would need the file index and recoverable file keys, protected independently of the original handset. Copying a device-bound Keystore key is not a migration plan. The team must design and test an explicit export, protection and restore process before offering controller replacement.

Until that exists, the prototype must state that losing or resetting the controller can make the vault unrecoverable. Recovery of an offline storage host and recovery from losing the controller are separate capabilities.

## Failure handling and repair

| Event | Intended response |
| --- | --- |
| Host disconnects before write confirmation | Keep the fragment pending and retry within the configured budget. |
| Host disconnects after confirmation | Mark its copy unreachable. Check the other copy before offering restore. |
| Host returns altered bytes | Reject the fragment and try a verified alternate copy. |
| Host storage fills unexpectedly | Release or expire the reservation and find another eligible destination. |
| Both hosts disappear | Preserve the index and show which hosts are required. |
| Controller app restarts | Reload durable transfer records and reconcile them with hosts. |
| Controller loses keys | Report that encrypted copies alone cannot restore the file. |
| Owner pauses hosting | Stop new reservations and show the impact on active operations. |

Repair restores the desired number of copies after a host returns or a replacement is approved. The controller first verifies a surviving fragment, writes it to a different eligible host, waits for confirmation and updates the index. It must not remove the last known good copy to make room for an unconfirmed replacement.

Automatic repair is a later milestone if it cannot be completed and tested within the prototype window. The demonstration can use a visible owner-triggered repair action.

## Storage modes and future network expansion

| Mode | Discovery and permission | Planned scope |
| --- | --- | --- |
| Private Only | Explicit QR pairing and approved device identities | First prototype, same local network |
| Local Wi-Fi | Discover compatible hosts nearby, then obtain permission before use | Later expansion with local discovery |
| Global Cluster | Find authorised remote hosts through a coordinator | Later research and implementation |

Discovery never grants permission by itself. Local operation without internet depends on reachable peers and valid local identities. Remote connectivity may require NAT traversal or an encrypted relay. Those are additional components with operational costs.

A later coordinator could advertise endpoints and coordinate accounts. Its data policy would have to specify exactly which metadata it receives. This proposal does not assume the earlier project’s coordinator or server-side file manifest design. The initial vault index remains on the controller.

## Android resource and lifecycle design

The user would explicitly start hosting and see ongoing activity with a stop control. Long transfers need resumable progress and a lifecycle design appropriate to the target Android version. Foreground services are subject to platform restrictions and require visible user-facing activity, as explained in the [Android foreground service documentation](https://developer.android.com/develop/background-work/services/fgs).

The app would use the system file picker for selected files, keep encrypted host data in app-managed storage and request only permissions needed for the selected workflow. Battery and thermal readings would be collected at a bounded rate and refreshed before decisions. Status queries must not become continuous high-frequency polling.

Testing must include a locked screen, app backgrounding, host reboot, Wi-Fi changes and owner cancellation. An app that works only while every screen is open is an incomplete hosting prototype. Persistent unattended hosting across Android versions is an engineering problem to validate on actual devices.

## Screen and interaction plan

| Screen | What the owner needs to know | Main action |
| --- | --- | --- |
| Home | Usable capacity, reachable hosts and files needing attention | Save a file |
| Trusted Devices | Identity, storage allowance, last seen and hosting policy | Pair or manage a host |
| Save File | File size, desired copies, recommended hosts and required capacity | Confirm transfer |
| Transfer | Confirmed progress, pending copies and current reason for waiting | Pause or cancel |
| File Details | Current recoverability and host locations | Restore or repair |
| Host Dashboard | Space contributed, active transfers and operating limits | Pause hosting |
| Advisor Details | Evidence, missing readings and recommendation reasons | Inspect the decision |

Status must use words and icons as well as colour. A completed animation should not imply a verified save while fragments remain pending. File names, progress and errors should remain readable with large text settings.

## Development milestones and acceptance criteria

| Milestone | Deliverable | Evidence of completion |
| --- | --- | --- |
| Trusted connection | Pair two devices and enforce quotas | An unpaired request fails and an approved request succeeds. |
| Private file round trip | Encrypt, upload, retrieve and decrypt | Restored synthetic files match the originals. |
| Transfer durability | Resume interrupted uploads | Confirmed fragments survive app restarts without duplicate allocation. |
| Device telemetry | Collect timestamped health samples | Missing and stale readings are visible. |
| Advisor | Train and run a versioned model locally | Held-out results and measured inference time are recorded. |
| Placement | Apply predictions after eligibility checks | Router never writes to an excluded host. |
| Redundancy | Maintain copies on separate hosts | Restore succeeds with either host offline. |
| Presentation | Demonstrate on the target phone | A reproducible live scenario shows the complete workflow. |

This order establishes a working storage path before measuring whether prediction improves placement. Broader host support, remote networking, automatic migration and team administration follow the first complete and measured prototype.

## Business assumptions and adoption

The intended early adopter already owns at least one compatible spare device and has a use for private local storage. A person who needs access from anywhere with no device maintenance may prefer a managed service. User interviews should establish whether maintaining spare hosts is acceptable and whether recovery status is understandable.

A personal edition could support a small private vault. A later team subscription could fund device policies, administration and recovery tooling. Pricing, willingness to pay and support costs remain open questions. Charging for a subscription does not remove the need to budget for electricity, device wear, software maintenance and any future relay traffic.

A pilot should measure weekly active hosts, completed restores, support incidents, battery impact and continued use after the first demonstration. Reusing hardware offers value only if the devices remain useful and the storage experience is dependable.

## Competition fit and build evidence

The proposed Open Innovation entry puts the Android phone at the centre of both storage control and AI inference. The prototype would use permitted public tools and attributed dependencies. A team of one to three could divide the work among Android experience, secure transfers, and model evaluation, with a single-person team completing those milestones sequentially.

For the final, the intended evidence is a working handset demonstration, a documented benchmark against simpler placement strategies and a clear account of limitations. Device profiling would cover battery, heat, memory and computation alongside transfer outcomes. The team would cooperate with the organiser’s required build tracking.

All competition work must follow the event’s originality and build-window requirements. Public dependencies need attribution and compatible licences. This README describes planned work and does not establish eligibility or claim that the proposed advisor is already implemented. See the [official competition terms](https://iqoobuilderscup.reskilll.com/terms/) for the applicable rules.

## Glossary

| Term | Meaning in MeshVault |
| --- | --- |
| Vault | One owner’s files, keys, index and storage policies |
| Node or host | A paired device contributing storage |
| Controller | The Android phone managing the vault |
| Fragment or shard | A portion of encrypted file data sent as a storage unit |
| Replica | An additional copy of the same encrypted fragment |
| Manifest or file index | The protected record needed to locate, order and check fragments |
| Integrity | Evidence that data has not changed unexpectedly |
| Availability | Whether the required data can be reached now |
| Intelligent Node Advisor | The on-device transfer-success prediction component |
| SmartRouter | The component enforcing policy and deciding placement |
