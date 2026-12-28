# PiSS
# Pi-Pico-SIP-Server
## Is it the tiniest, lowest power, fully featured SIP server?

PR2040 Pico W

Need nothing else, just flash it.
With some basic SIP knowledge it takes minutes to configure.
Best for home or small office.

In my probably less than complete testing it appeared very robust and works great.

With TLS enabled, for Trunk 1 need to forward only media port (configurable). Without TLS - also a SIP port. Tested behind NAT with SIP.Linphone.org

## Highlights:
- Configuration and monitoring is over USB Serial ANSI terminal.
- Firmware written in C for Pico W (RP2040), Pico SDK 2.3.1
- **16 extensions, 16 simultaneous calls, 4 trunks.**
- Only trunk 1 has TLS, SRTP, media proxy and alpha-numeric dialing. All are separately optional.
- Built-in echo and tone tests. Echo is true media reflector rather that hairpin addressing, so full path to the server is tested.
- It is generally exclusively a SIP Registrar. Media connected directly between phones, bypassing this server. Exception is Trunk 1 that can optionally have proxied media.
- No mess with dial-plans. Simple check boxes for incoming calls from trunks and dial prefix for outgoing trunks.

## What it is:
- Registrar plus stateful signalling proxy. SDP passes through and no RTP, except trunk 1 with media proxy on, and *43/*44.
- Trunk 1 only: TLS 1.2 option and media proxy option with a first media UDP port (default 20000, up to 4 calls, ports to +14). Provider certificate not verified. SRTP option: SDES, AES_CM_128_HMAC_SHA1_80/32, provider side only, mandatory when on, no SRTCP or MKI; phones must use plain RTP.
- Server stays in the call path by rewriting Contact. Call-ID and tags are unchanged.
- Trunks: outbound registration and INVITE digest auth (CSeq offset toward the provider), From/To rewrite, per-trunk User-Agent string.
- Incoming trunk calls ring every ticked, registered extension at once; first answer wins. Ticks (T1-T4) are set per extension.
- Status bar shows uptime.
- Network settings: DHCP or static IP, netmask, gateway, DNS.
- Echo test at *43. The server answers with PCMU, plays a stored "echo test" prompt, then reflects the caller's RTP. UDP 16000-16006, 4 sessions, 5 minute limit.
- Tone test at *44: steady 400 Hz PCMU from the server.
- Fixed limits: 16 extensions, 4 trunks, 16 calls (4 trunk calls dialing/ringing at once). Config kept in two flash slots with CRC.
- A trunk with no dial prefix takes every non-extension number.
- Terminal: fixed 80x24 windowed screens redrawn in place, so nothing goes to scroll-back.
- Trunk 1 "Allow letters" option (default off): names dialed; trunks 2-4 take digits and * # + only. 31 characters max including prefix.

## What it is not:
- Trunks 2-4 do not have: SIP over TCP or TLS, certificate verification, SRTCP, ring order or delay, SRV lookup, tested transfer (REFER).

