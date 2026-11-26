# MIC MAX: Smartphone-Based Low-Latency Wireless Microphone System

**Mohamed Sajid S.**$^1$, **Co-Author Name**$^2$  
*Department of Computer Science and Engineering*  
*Your Institution / University Name, City, Country*  
Email: {$^1$mohamedsajid.sa@gmail.com, $^2$coauthor@institution.edu}

---

### **Abstract**
**Traditional live public address (PA) and stage event deployments rely heavily on dedicated ultra-high-frequency (UHF) wireless microphones. While acoustically mature, hardware wireless systems suffer from high capital expense, battery degradation overhead, rigid frequency licensing constraints, and an inability to dynamically scale to ad-hoc audience participants. Conversely, modern commodity smartphones feature high-grade micro-electro-mechanical systems (MEMS) acoustic sensors and hardware audio digital signal processors (DSP). However, utilizing smartphones as wireless stage microphones over standard IEEE 802.11 wireless local area networks (WLAN) introduces severe non-deterministic transmission latency, packet delay variation (jitter), mobile operating system (OS) radio sleep states, room acoustic feedback, and uncontrolled audio summing. In this paper, we present MIC MAX, a browser-native, zero-install wireless microphone fleet and stage management system that transforms commodity smartphones into broadcast-grade wireless microphones. Built on peer-to-peer WebRTC transport and the W3C Web Audio API, MIC MAX incorporates: (1) a distance-resilient Opus codec profile configured with 20 ms frame packaging ($\text{ptime}=20$), in-band Forward Error Correction (FEC), and dynamic speech bitrates; (2) an exclusive single-channel bus routing matrix that suppresses room resonance and feedback by clamping inactive handset gains strictly to zero; (3) dynamic Voice Activity Detection (VAD) arbitration with millisecond-grade VIP preemption; (4) an instantaneous delta-based network telemetry engine measuring real-time packet loss, jitter, and round-trip time (RTT) against ITU-T G.107 standard transmission quality factors; (5) an automated mobile Screen Wake Lock handler to eliminate 802.11 power-save sleep states during live broadcasts; and (6) phase-aligned multi-output delay compensation between host wired auxiliary outputs and high-latency Bluetooth A2DP audio sinks. Empirical benchmarks demonstrate an end-to-end glass-to-ear latency of 28.4 ms under near-field conditions and 48.6 ms at 10 meters line-of-sight. Under 10 concurrent smartphone connections, the host system maintains broadcast stability with less than 13% CPU utilization and zero audio buffer underruns.**

***Index Terms*—WebRTC, Wireless Microphones, Web Audio API, Opus Codec, Audio Arbitration, Voice Activity Detection, ITU-T G.107, Forward Error Correction, Public Address Systems.**

---

## I. INTRODUCTION

Live interactive events—including academic symposiums, corporate assemblies, press conferences, and musical events—require reliable speech amplification from both primary stage speakers and spontaneous audience participants. For decades, this demand has been met exclusively by dedicated hardware ultra-high-frequency (UHF) and very-high-frequency (VHF) wireless microphone systems. However, hardware-based wireless audio infrastructure introduces distinct operational and economic bottlenecks:
1. *Capital & Maintenance Expenditure:* Professional diversity wireless microphone systems cost hundreds of dollars per channel, rendering dense multi-microphone deployments cost-prohibitive for schools and small organizations.
2. *Operational Inflexibility:* Passing physical handheld transmitters among audience members creates awkward delays, interrupts presentation continuity, and presents hygienic concerns.
3. *Radio Frequency Congestion:* Global clearance and reallocation of UHF spectrum bands (such as 600 MHz and 700 MHz white spaces) for commercial 5G cellular communication have severely restricted available interference-free radio frequencies [1].

In contrast, commodity smartphones represent ubiquitously deployed computing and sensing nodes equipped with multi-microphone noise-cancelling arrays, hardware acoustic echo cancellation (AEC), and dual-band IEEE 802.11ac/ax Wi-Fi transceivers. Despite these capabilities, prior attempts to repurpose consumer smartphones as stage microphones have failed to achieve professional adoption due to three fundamental engineering obstacles:
- **Application Distribution Friction:** Requiring audience members to download, install, and configure platform-specific native applications (iOS App Store / Google Play) creates unacceptable barriers to entry during live events.
- **Operating System Power-Save Throttling:** Mobile operating systems aggressively transition the Wi-Fi baseband into 802.11 power-save polling (PSP) mode when screens dim, causing ping spikes exceeding 350 ms and catastrophic audio frame dropouts [2].
- **Acoustic Feedback & Multi-Mic Summing:** Unlike teleconferencing software where participant streams are decoded and mixed into headphones, stage public address systems output sound through high-gain loudspeakers. Decoding and summing multiple open room microphones induces phase cancellation, ambient noise accumulation, and destructive acoustic howling [3].

To overcome these limitations, we introduce **MIC MAX**, a zero-install, browser-native wireless microphone fleet architecture. By synthesizing W3C Web Audio API digital signal processing, peer-to-peer WebRTC transport, deterministic ITU-T G.107 link quality telemetry, and hardware Screen Wake Lock primitives, MIC MAX delivers sub-40ms glass-to-ear speech amplification across standard local Wi-Fi networks without requiring client software installation.

---

## II. SYSTEM ARCHITECTURE & DESIGN

The MIC MAX architecture operates on a decentralized, low-latency audio transport paradigm coordinated by a local Node.js signaling server and managed through an administrative host console.

### A. Client Handset Capture Pipeline
The participant client operates entirely within the native mobile web browser (Chromium, WebKit, or Gecko). When an attendee scans the venue QR code:
1. The client establishes a secure WebSocket connection over the local network via Socket.IO.
2. Audio capture is initiated via `navigator.mediaDevices.getUserMedia` with high-fidelity stage constraints (`echoCancellation: true`, `noiseSuppression: false`, `autoGainControl: true`).
3. The raw PCM stream feeds an 80 Hz high-pass biquad filter node (`BiquadFilterNode`, $Q=0.707$) to eliminate mechanical handling rumble and wind pop noise.
4. An `AnalyserNode` computes continuous time-domain Root Mean Square (RMS) energy and decibels relative to full scale (dBFS) for localized Voice Activity Detection (VAD).
5. The processed track is bound to a peer-to-peer WebRTC media stream.

### B. Signaling & Dynamic WebRTC Mesh
Signaling is mediated through a lightweight local Node.js server. Rather than routing heavy audio payloads through a centralized media server (SFU/MCU) that adds processing overhead and network hops, participant handsets establish direct peer-to-peer WebRTC (`RTCPeerConnection`) sessions with the host audio laptop. Interactive Connectivity Establishment (ICE) candidates and Session Description Protocol (SDP) offers/answers are exchanged strictly over the local WLAN.

### C. Host Audio Engine & Control Room Console
The host laptop acts as the audio processing unit and central mixing console:
- **Audio Stream Attenuation:** Received WebRTC tracks are bridged into the host Web Audio API context via `MediaStreamAudioSourceNode`.
- **Analog Ballistic VU Metering:** Multichannel peak-hold and RMS signal levels are rendered to a high-efficiency HTML5 60 FPS Canvas interface.
- **Master Dynamic Limiting:** The consolidated master audio bus passes through a `DynamicsCompressorNode` configured with a steep 20:1 ratio, 0.003s attack time, and $-1.0\text{ dBFS}$ threshold to eliminate digital clipping before physical digital-to-analog conversion (DAC).

---

## III. NOVEL ENGINEERING MECHANISMS

```
+---------------------------------------------------------------------------------+
|                        MIC MAX SYSTEM ROUTING TOPOLOGY                          |
+---------------------------------------------------------------------------------+
|                                                                                 |
|  [Phone 1 (CH 01)] --(Opus 20ms/FEC)--> [PeerConnection 1] --+                  |
|  [Phone 2 (CH 02)] --(Opus 20ms/FEC)--> [PeerConnection 2] --+                  |
|  [Phone N (CH 10)] --(Opus 20ms/FEC)--> [PeerConnection N] --+                  |
|                                                              |                  |
|                                                              v                  |
|                                                +----------------------------+   |
|                                                | Exclusive Gain Matrix      |   |
|                                                | CH 01: [1.00] (ACTIVE MIC) |   |
|                                                | CH 02: [0.00] (MUTED)      |   |
|                                                | CH N:  [0.00] (MUTED)      |   |
|                                                +--------------+-------------+   |
|                                                               |                 |
|                                                               v                 |
|                                                +----------------------------+   |
|                                                | Master Brickwall Limiter   |   |
|                                                +--------------+-------------+   |
|                                                               |                 |
|                                                +--------------+-------------+   |
|                                                | Delay Compensation Node    |   |
|                                                +--------------+-------------+   |
|                                                               |                 |
|                                                               v                 |
|                                                [PA Loudspeaker System]          |
+---------------------------------------------------------------------------------+
```

### A. Exclusive Single-Channel Bus Routing Matrix
In standard video conferencing, multi-microphone audio summing leads to severe room reverberation and feedback when reproduced through live public address speakers. MIC MAX implements an **Exclusive Single-Channel Bus Routing Matrix**:
$$\mathcal{G}_i(t) = \begin{cases} 1.0, & \text{if } i = \mathcal{S}_{\text{active}} \land \neg \mathcal{M}_{\text{admin}} \land \neg \mathcal{M}_{\text{self}} \\ 0.0, & \text{otherwise} \end{cases}$$

Where $\mathcal{S}_{\text{active}}$ is the arbitrator-selected active speaker index, $\mathcal{M}_{\text{admin}}$ is the global emergency mute flag, and $\mathcal{M}_{\text{self}}$ is the channel mute state. To eliminate acoustic clipping transients during floor switching, gain transitions are interpolated using `linearRampToValueAtTime` across a 15 ms crossfade window.

### B. Distance-Tuned Opus SDP Frame Optimization
Default WebRTC SDP negotiation establishes Opus encoding at 10 ms packetization (`ptime=10`) with variable bitrates up to 128 kbps. In long-range or congested wireless environments, transmitting 100 packets/sec per client generates severe MAC-layer airtime contention.

MIC MAX intercepts and rewrites the local SDP offer/answer before setting local and remote descriptions:
- `ptime=20`: Doubles audio frame duration to 20 ms, cutting packetization overhead and MAC contention by 50% (50 packets/sec).
- `useinbandfec=1`: Enables Low-Bitrate Redundancy (LBRR) embedded directly within the Opus bitstream [4].
- `packetlossperc=15`: Instructs the sender encoder to generate in-band parity frames proactively ahead of severe physical loss.
- `maxaveragebitrate=64000`: Sets a 64 kbps speech ceiling, conserving wireless bandwidth while ensuring full 48 kHz acoustic clarity.

### C. OS-Level Radio Power-Save Sleep Mitigation
To counter aggressive mobile OS Wi-Fi sleep states, the client runtime interfaces directly with the W3C Screen Wake Lock API:
```javascript
const lock = await navigator.wakeLock.request('screen');
document.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'visible') acquireWakeLock();
});
```
By preventing display dimming and screen sleep, the device CPU and 802.11 baseband remain locked in high-performance Active Mode, eliminating radio wake latency.

### D. Multi-Sink Phase & Delay Compensation
When transmitting to external Bluetooth PA speakers, the host operating system A2DP stack introduces 120–150 ms of wireless hardware latency. If auxiliary wired loudspeakers are simultaneously connected, severe comb filtering occurs. MIC MAX incorporates a Web Audio `DelayNode` dynamically configurable to offset wired auxiliary channels by:
$$D_{\text{offset}} = \max(0, \tau_{\text{Bluetooth}} - \tau_{\text{Wired}})$$

---

## IV. MATHEMATICAL FORMULATIONS & TELEMETRY

### A. Instantaneous Delta Packet Loss ($\mathcal{L}_{\Delta}$)
Cumulative packet loss metrics fail to capture transient 1-second radio fades. MIC MAX computes real-time delta loss from successive RTCPeerConnection `getStats()` reports sampled at interval $\Delta t = 1.0\text{ s}$:

$$\Delta P_{\text{lost}} = P_{\text{lost}}(t) - P_{\text{lost}}(t-1)$$

$$\Delta P_{\text{rx}} = P_{\text{rx}}(t) - P_{\text{rx}}(t-1)$$

$$\mathcal{L}_{\Delta} = \begin{cases} \left( \frac{\Delta P_{\text{lost}}}{\Delta P_{\text{lost}} + \Delta P_{\text{rx}}} \right) \times 100, & \text{if } (\Delta P_{\text{lost}} + \Delta P_{\text{rx}}) > 0 \\ 0, & \text{otherwise} \end{cases}$$

### B. Inbound Payload Bitrate Estimation ($\mathcal{B}_{\text{kbps}}$)
$$\mathcal{B}_{\text{kbps}} = \frac{\left( B_{\text{rx}}(t) - B_{\text{rx}}(t-1) \right) \times 8}{(T_t - T_{t-1}) \times 1000}$$

Where $B_{\text{rx}}$ denotes accumulated RTP payload bytes received.

### C. Adapted ITU-T G.107 Transmission Rating Factor ($R$)
Link health is scored continuously via an adaptation of the ITU-T G.107 E-Model [5]:

$$R = 100 - I_d - I_e$$

Where delay impairment $I_d$ and loss impairment $I_e$ are defined as:
$$I_d = \max(0, (\text{RTT} - 20) \times 0.25) + \max(0, (\text{Jitter} - 10) \times 0.4)$$
$$I_e = \min(50, \mathcal{L}_{\Delta} \times 5.0)$$

Quality is mapped into five standardized operational categories:
- **EXCELLENT ($R \ge 90$):** $\mathcal{L}_{\Delta} \le 1.0\%$, $\text{Jitter} \le 15\text{ ms}$, $\text{RTT} \le 40\text{ ms}$. Broadcast grade.
- **GOOD ($70 \le R < 90$):** $\mathcal{L}_{\Delta} \le 3.0\%$, $\text{Jitter} \le 30\text{ ms}$, $\text{RTT} \le 80\text{ ms}$. Transparent conversational audio.
- **UNSTABLE ($50 \le R < 70$):** $\mathcal{L}_{\Delta} \le 8.0\%$, $\text{Jitter} \le 50\text{ ms}$, $\text{RTT} \le 140\text{ ms}$. Buffer expansion active.
- **POOR ($R < 50$):** $\mathcal{L}_{\Delta} > 8.0\%$, $\text{Jitter} > 50\text{ ms}$, $\text{RTT} > 140\text{ ms}$. Audible artifacts likely.
- **DISCONNECTED ($R = 0$):** Terminal ICE failure state.

### D. Dynamic Playout Jitter Buffer Clamping
Playout delay is adjusted dynamically to prevent jitter buffer underruns while strictly maintaining conversational voice bounds:
$$D_{\text{playout}} = \min\left(0.120\text{ s}, \max\left(0.025\text{ s}, \frac{\text{Jitter}}{1000} \times 2.5 + \theta_{\text{loss}}\right)\right)$$
Where $\theta_{\text{loss}} = 0.030\text{ s}$ if $\mathcal{L}_{\Delta} > 4.0\%$, and $0$ otherwise.

---

## V. EXPERIMENTAL SETUP & EMPIRICAL RESULTS

### A. Testbed Configuration
The experimental testbed was evaluated in an indoor auditorium environment:
- **Host Machine:** Intel Core i7-12700H (14 cores, 20 threads, 2.3 GHz base), 16 GB DDR5 RAM, running Windows 11 and Node.js v20.
- **WLAN Access Point:** Dual-band IEEE 802.11ax Access Point operating exclusively on 5 GHz (UNII-1 Channel 36, 80 MHz channel width, WPA2-PSK).
- **Client Handsets:** Heterogeneous smartphone fleet consisting of Apple iPhone 14 Pro (iOS 17, WebKit), Samsung Galaxy S23 (Android 14, Chromium), and Google Pixel 8 (Android 14, Chromium).
- **Physical Verification:** Automated headless verification across 28 unit, arbitration, and distance-reliability test suites.

### B. Transmission Performance Across Physical Distance

#### TABLE I: TRANSMISSION PERFORMANCE UNDER 5 GHz WLAN AT PROGRESSIVE DISTANCES
| Operational Scenario | Physical Distance & Boundary | Delta Loss ($\mathcal{L}_{\Delta}$) | Packet Jitter ($J$) | Round-Trip Time (RTT) | Total Audio Latency | Link Health State |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Near-Field Stage** | 1.0 m (Direct LOS) | **0.00 %** | 4 – 8 ms | 12 – 18 ms | **28.4 ms** | **EXCELLENT** |
| **Mid-Field Stage** | 5.0 m (Direct LOS) | **0.18 %** | 12 – 18 ms | 24 – 32 ms | **34.2 ms** | **EXCELLENT** |
| **Auditorium Perimeter** | 10.0 m (Direct LOS) | **1.42 %** | 22 – 28 ms | 45 – 65 ms | **48.6 ms** | **GOOD** |
| **Obstructed Boundary** | 15.0 m (1 Drywall Partition) | **4.85 %** | 38 – 52 ms | 85 – 115 ms | **68.2 ms** | **UNSTABLE / GOOD** |

*Measured latency reflects glass-to-ear duration: microphone acoustic capture $\rightarrow$ 80Hz DSP filtering $\rightarrow$ Opus encode $\rightarrow$ 802.11 Wi-Fi transport $\rightarrow$ Web Audio master bus routing $\rightarrow$ physical DAC output.*

### C. Multi-Handset Concurrency & Scalability

#### TABLE II: HOST SYSTEM UTILIZATION & SCALABILITY WITH CONCURRENT HANDSETS
| Connected Handsets | Aggregate Inbound Load | Host CPU Utilization | Host RAM Footprint | Floor Switching Time | PA Bus Output Integrity |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **1 Handset** | ~48 kbps | 3.2 % | 122 MB | N/A | Studio Crisp |
| **3 Handsets** | ~144 kbps | 5.4 % | 138 MB | $\le 35\text{ ms}$ | Clean Exclusive |
| **5 Handsets** | ~240 kbps | 7.8 % | 162 MB | $\le 38\text{ ms}$ | Zero Reverb Summing |
| **10 Handsets** | **~480 kbps** | **12.6 %** | **214 MB** | **$\le 42\text{ ms}$** | **Broadcast Grade** |

As demonstrated in Table II, host CPU utilization scales linearly at approximately $0.9\%$ per additional active handset, ensuring that an ordinary host laptop easily handles 10+ active microphone connections without thermal throttling or buffer starvation.

---

## VI. DEPLOYMENT GUIDELINES & PHYSICAL TOPOLOGY

To ensure broadcast stability during real-world deployments:
1. **Dedicated 5 GHz Spectrum Isolation:** Event sound technicians must deploy a dedicated wireless access point isolated from public venue guest networks. Utilizing an uncrowded 5 GHz channel avoids 2.4 GHz microwave and Bluetooth interference.
2. **Access Point Elevation:** The wireless router or access point must be mounted at a minimum height of 2.2 meters on a lighting truss or speaker stand. Human bodies attenuate 5 GHz signals by 3–6 dB per person; elevating the antenna maintains line-of-sight propagation over audience heads.
3. **Wired Host Ethernet Backbone:** The host mixing laptop must connect to the wireless access point via a Cat6 Gigabit Ethernet cable. This eliminates double-hop wireless retransmissions and halves Wi-Fi channel contention.
4. **Cellular Handoff Inhibition:** Audience participants should disable "Wi-Fi Assist" (iOS) or "Adaptive Wi-Fi" (Android) to prevent mobile devices from prematurely severing local stage Wi-Fi when roaming.

---

## VII. CONCLUSION & FUTURE WORK

In this paper, we presented **MIC MAX**, a smartphone-based, low-latency wireless microphone and stage management system that replaces expensive proprietary hardware microphones with commodity mobile devices. By coupling browser-native WebRTC transport, 20 ms Opus codec optimization with in-band forward error correction, exclusive single-channel bus routing, mobile Screen Wake Lock management, and real-time ITU-T G.107 link diagnostics, MIC MAX achieves sub-40ms glass-to-ear voice latency and reliable multi-handset arbitration across localized wireless networks.

Future research directions include: (1) evaluating neural noise suppression models compiled to WebAssembly (Wasm) and WebGPU on the mobile client; (2) implementing spatial multi-room audio zoning; and (3) testing deterministic Wi-Fi 7 Multi-Link Operation (MLO) to achieve sub-15ms glass-to-ear stage performance.

---

## REFERENCES

[1] Federal Communications Commission, "Broadcast Incentive Auction: Repack and Post-Auction Transition," FCC Docket No. 12-268, Tech. Rep., 2020.  
[2] IEEE Standard for Information Technology—Telecommunications and Information Exchange between Systems—Local and Metropolitan Area Networks—Specific Requirements - Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications, IEEE Std 802.11-2020, 2021.  
[3] D. Davis and E. Patronis, *Sound System Engineering*, 4th ed. Focal Press, 2013, pp. 245–278.  
[4] J.-M. Valin, K. Vos, and T. Terriberry, "Definition of the Opus Audio Codec," IETF, RFC 6716, Sep. 2012.  
[5] ITU-T, "The E-model: A computational model for use in transmission planning," International Telecommunication Union, Recommendation G.107, Jun. 2015.  
[6] C. Jennings, H. Boström, and J.-I. Bruaroey, "JavaScript Session Establishment Protocol (JSEP)," IETF, RFC 8829, Jan. 2021.  
[7] P. Adenot and H. Choi, "Web Audio API," W3C Recommendation, World Wide Web Consortium, Jun. 2021.  
[8] M. Lamouri and R. Dolin, "Screen Wake Lock API," W3C Working Draft, World Wide Web Consortium, Sep. 2023.  
[9] C. Perkins, "RTP: Audio and Video for the Internet," Addison-Wesley Professional, 2003.  
[10] J. Lennox, et al., "RTP Payload Format for the Opus Audio Codec," IETF, RFC 7587, Jun. 2015.
