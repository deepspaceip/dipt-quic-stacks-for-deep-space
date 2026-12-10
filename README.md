# QUIC Stacks for Deep Space

QUIC can not be used as is for deep space use case (except for direct Moon connectivity, see below). The stack needs to be configured with the right knobs. This document list some QUIC stacks and their readiness for having the right knobs. Most QUIC stacks have plenty of options for configuration, but sometimes lacks some to be exposed. QUIC profiling for deep space is discussed in details in [draft-ietf-tiptop-quic-profile](https://datatracker.ietf.org/doc/draft-ietf-tiptop-quic-profile/). An exhaustive [list of QUIC stacks](https://github.com/quicwg/quicwg.github.io/blob/main/implementations.md) is available as well as an [interoperability table](https://interop.seemann.io).

However, for direct, aka without intermittence, Earth-Moon connectivity where the RTT < 3 seconds, then QUIC works, even with standard congestion controllers, but is less optimized, by unneeded retransmissions, specially at the beginning of the connection. If the QUIC stack is configured with the right values, then those unneeded retransmissions do not appear anymore.

## Required Configuration Options
The following are the key required configuration options that should be exposed in the API of the QUIC stack:
* initial_rtt: sets the expected RTT of the connection at start
* max_idle_timeout: sets the duration when if the other peer has not sent anything, it closes the connection
* congestion controller: on Internet, congestion controller have fast closed loop to react to congestion. In deep space, with seconds, minutes or hours of delay, fast closed loop and reaction can't be achieved. However, in deep space, orchestration enables trafic engineering to avoid congestion by design. So in deep space, an open-loop rate-based controller or similar is more appropriate, unless the delays are small, such as direct connectivity to Moon, in which case, standard congestion controllers do work, but are less optimized.

There are many other options to configure but the listed ones above are the most important.

It should be noted that neither the protocol itself nor the stack is modified. It is only some parameters/options that are configured. Setting those parameters keep the running stack as fully compliant to RFC9000, RFC9001, RFC9002, ...

## Deep Space Readiness of some QUIC Stacks

The table reflects the main branch of each stack as of the time of the commit. 

We have contributed through pull requests and patches the Quinn rate-based controller ([quinn-rs/quinn#2556][quinn-rate-pr]), the initial_rtt exposed API knob for both Cloudflare Quiche ([cloudflare/quiche#2053][cf-rtt-pr]) and Mozilla Neqo ([mozilla/neqo#2825][neqo-rtt-pr]), and the initial_rtt settings of HAProxy ([haproxy/haproxy@00467fc][haproxy-rtt-commit]). The pull requests and patches were merged. We have also submitted the initial_rtt directive of nginx ([nginx/nginx#2104][nginx-rtt-pr]), and for linuxquic the removal of the 6 second limit on initial_rtt ([lxin/quic#135][lxq-rtt-pr]) and a Retry token lifetime that follows initial_rtt ([lxin/quic#136][lxq-retry-pr]). These are identified in the table.

When a fork was needed to add a feature but it has not been submitted to or merged by the upstream maintainers, the fork, located in [github.com/deepspaceip](https://github.com/deepspaceip), is listed in the cell.

| QUIC stack | initial_rtt | max_idle_timeout | Open-loop congestion controller | Noop congestion controller | Standard Congestion controllers implemented |
|---|---|---|---|---|---|
| [Quinn](https://github.com/quinn-rs/quinn) (Rust) | [`TransportConfig.initial_rtt`][quinn-rtt] | [`TransportConfig.max_idle_timeout`][quinn-idle] | Sending rate cap: [`TransportConfig.max_outgoing_bytes_per_second`][quinn-rate]. Contributed in [quinn-rs/quinn#2556][quinn-rate-pr] (merged) | Not built in. However, a controller implementing the public [`Controller`][quinn-controller] trait is set with [`TransportConfig.congestion_controller_factory`][quinn-ccf], and a `NoCC` controller is implemented in [dipt-quic-workbench](https://github.com/deepspaceip/dipt-quic-workbench/blob/main/quinn-workbench/src/quinn_extensions/no_cc.rs) | NewReno, CUBIC (default), BBRv3 is proposed in [quinn-rs/quinn#2481](https://github.com/quinn-rs/quinn/pull/2481) (open) |
| [Cloudflare quiche](https://github.com/cloudflare/quiche) (Rust) | [`Config.set_initial_rtt`][cf-rtt]. Contributed in [cloudflare/quiche#2053][cf-rtt-pr] (merged) | [`Config.set_max_idle_timeout`][cf-idle] | Pacing rate cap: [`Config.set_max_pacing_rate`][cf-rate] | [`CongestionControlAlgorithm.CongestionWindowUnchecked`][cf-unchecked] Fork: [deepspaceip/deepspace-quiche](https://github.com/deepspaceip/deepspace-quiche) adds a [`nocc`](https://github.com/deepspaceip/deepspace-quiche/blob/master/quiche/src/recovery/congestion/nocc.rs) controller | Reno, CUBIC (default), BBRv2 |
| [mvfst](https://github.com/meta/mvfst) (C++) | [`TransportSettings.initialRtt`][mvfst-rtt] | [`TransportSettings.idleTimeout`][mvfst-idle], but the value received from the peer is clamped to a maximum of 10 minutes ([`kMaxIdleTimeout`][mvfst-idle-max]) | Pacing rate cap: [`QuicSocketLite.setMaxPacingRate`][mvfst-rate] | [`CongestionControlType.None`][mvfst-none], set with [`TransportSettings.defaultCongestionController`][mvfst-cc]. A custom controller can also be installed with `setCongestionControllerFactory` | CUBIC (default), NewReno, Copa, BBRv1, BBRv2, BBRv3, C4, Cuback |
| [linuxquic](https://github.com/lxin/quic) (C, Linux kernel) | [`quic_config.initial_smoothed_rtt`][lxq-rtt]. value is limited to a maximum of 6 seconds ([`QUIC_RTT_MAX`][lxq-rtt-max]), and RTT samples above that maximum are discarded. Fork: [deepspaceip/dipt-linux-kernel-quic](https://github.com/deepspaceip/dipt-linux-kernel-quic/tree/feature/initial-rtt-limit) (branch `feature/initial-rtt-limit`) raises the maximum to about 71 minutes (32-bit microseconds) and accepts RTT samples up to that maximum. Submitted in [lxin/quic#135][lxq-rtt-pr] (open). Branch [`feature/retry-token-lifetime`](https://github.com/deepspaceip/dipt-linux-kernel-quic/tree/feature/retry-token-lifetime) makes the Retry token lifetime (3 seconds) follow `initial_smoothed_rtt`. Submitted in [lxin/quic#136][lxq-retry-pr] (open) | [`quic_transport_param.max_idle_timeout`][lxq-idle] (32-bit microseconds: maximum of about 71 minutes) | Pacing rate cap: the `SO_MAX_PACING_RATE` socket option, read as [`sk_max_pacing_rate`][lxq-rate] | No. The controller is selected from a closed enum ([`quic_cong_algo`][lxq-cc]) | NewReno (default), CUBIC |
| [Google QUICHE](https://github.com/google/quiche) (C++) | [`QuicSentPacketManager.SetInitialRtt`][g-rtt] and [`QuicConfig.SetInitialRoundTripTimeUsToSend`][g-rtt-send], but the value is clamped to a maximum of 1 second ([`kMaxInitialRoundTripTimeUs`][g-rtt-max]) | [`QuicConfig.SetIdleNetworkTimeout`][g-idle] | Pacing rate cap: [`QuicConnection.SetMaxPacingRate`][g-rate] | No. A custom `SendAlgorithmInterface` can be installed with [`QuicSentPacketManager.SetSendAlgorithm`][g-setalgo] | Reno, CUBIC, BBRv1, BBRv2, BBRv3, Prague (L4S) |
| [Mozilla Neqo](https://github.com/mozilla/neqo) (Rust) | [`ConnectionParameters.initial_rtt`][neqo-rtt]. Contributed in [mozilla/neqo#2825][neqo-rtt-pr] (merged) | [`ConnectionParameters.idle_timeout`][neqo-idle] | No. Pacing can only be turned on or off | No. The controller is selected from a closed enum | NewReno, CUBIC (default) |
| [quicly](https://github.com/h2o/quicly) (C lang) | [`quicly_loss_conf_t.default_initial_rtt`][quicly-rtt] | [`quicly_transport_parameters_t.max_idle_timeout`][quicly-idle] | No. Pacing can only be turned on or off, or scaled with a multiplier | Not built in. However, a controller implementing the public `quicly_cc_type_t` interface is set with [`quicly_cc_conf_t.init_cc`][quicly-cc] | Reno (default), CUBIC, Pico, Cuback |
| [XQUIC](https://github.com/alibaba/xquic) (C lang) | [`xqc_conn_settings_t.initial_rtt`][xquic-rtt] | [`xqc_conn_settings_t.idle_time_out`][xquic-idle] | No. Pacing can only be turned on or off ([`xqc_conn_settings_t.pacing_on`][xquic-pacing]) | [`xqc_unlimited_cc_cb`][xquic-unlimited] (requires the `XQC_ENABLE_UNLIMITED` build option), set with [`xqc_conn_settings_t.cong_ctrl_callback`][xquic-cc], which also accepts a custom controller | CUBIC (default), BBRv1. NewReno, BBRv2, Copa and Unlimited are behind build options |
| [HAProxy](https://github.com/haproxy/haproxy) (C lang) | [`tune.quic.fe.cc.initial-rtt`][haproxy-rtt-fe] and [`tune.quic.be.cc.initial-rtt`][haproxy-rtt-be]. Contributed in [haproxy/haproxy@00467fc][haproxy-rtt-commit] (merged) | [`tune.quic.fe.max-idle-timeout`][haproxy-idle-fe] and [`tune.quic.be.max-idle-timeout`][haproxy-idle-be] | No. Pacing can only be turned on or off ([`tune.quic.fe.tx.pacing`][haproxy-pacing]) | [`quic-cc-algo nocc`][haproxy-cc] (fixed window; experimental, requires `expose-experimental-directives`) | NewReno, CUBIC (default), BBRv3, nocc |
| [MsQuic](https://github.com/microsoft/msquic) (C lang) | [`QUIC_SETTINGS.InitialRttMs`][msquic-rtt], but [`QUIC_SETTINGS.DisconnectTimeoutMs`][msquic-disc] (time to wait for an ACK before closing the connection) is limited to a maximum of 10 minutes | [`QUIC_SETTINGS.IdleTimeoutMs`][msquic-idle] | No. Pacing can only be turned on or off ([`QUIC_SETTINGS.PacingEnabled`][msquic-pacing]) | No. The controller is selected from a closed enum ([`QUIC_CONGESTION_CONTROL_ALGORITHM`][msquic-cc]) | CUBIC (default), BBR (preview feature) |
| [ngtcp2](https://github.com/ngtcp2/ngtcp2) (C lang) | [`ngtcp2_settings.initial_rtt`][ngtcp2-rtt] | [`ngtcp2_transport_params.max_idle_timeout`][ngtcp2-idle] | No | No. The controller is selected from a closed enum ([`ngtcp2_cc_algo`][ngtcp2-cc]) | Reno, CUBIC (default), BBR |
| [s2n-quic](https://github.com/aws/s2n-quic) (Rust) | [`Limits.with_initial_round_trip_time`][s2n-rtt] | [`Limits.with_max_idle_timeout`][s2n-idle] | No | Not built in. However, a controller implementing the [`CongestionController`][s2n-trait] trait is set with [`Builder.with_congestion_controller`][s2n-setcc]; this requires the `unstable-congestion-controller` cargo feature | CUBIC (default), BBRv2 |
| [Apple Swift Network Evolution](https://github.com/apple/swift-network-evolution) (Swift) | Fork: [deepspaceip/dipt-swift-network-evolution](https://github.com/deepspaceip/dipt-swift-network-evolution/tree/initialRTTAPI) (branch `initialRTTAPI`) adds [`QUICConnectionOptions.initialRTT`][swift-rtt] | [`QUICConnectionOptions.idleTimeout`][swift-idle] | No | No | CUBIC (default), LEDBAT, Prague (L4S) |
| [nginx](https://github.com/nginx/nginx) (C lang) | Fork: [deepspaceip/dipt-nginx](https://github.com/deepspaceip/dipt-nginx/tree/feature/quic-initial-rtt) (branch `feature/quic-initial-rtt`) adds the [`quic_initial_rtt`][nginx-rtt] directive. Submitted in [nginx/nginx#2104][nginx-rtt-pr] (open) | [`keepalive_timeout`][nginx-idle] directive (shared with HTTP keep-alive; there is no QUIC-specific directive) | No. No pacing | No. A single controller is [hard-coded][nginx-cc] | CUBIC |
| [aioquic](https://github.com/aiortc/aioquic) (Python) | [`QuicConfiguration.initial_rtt`][aioquic-rtt] (marked as internal, not guaranteed to be stable) | [`QuicConfiguration.idle_timeout`][aioquic-idle] | No | Not built in. However, a controller implementing `QuicCongestionControl` is registered with [`register_congestion_control`][aioquic-reg] and selected with [`QuicConfiguration.congestion_control_algorithm`][aioquic-cc] | NewReno (default), CUBIC |
| [kwik](https://github.com/ptrd/kwik) (Java) | Client only: [`QuicClientConnection.Builder.initialRtt`][kwik-rtt]. Server: constant [100 ms][kwik-rtt-server] | [`QuicClientConnection.Builder.maxIdleTimeout`][kwik-idle] and [`ServerConnectionConfig.Builder.maxIdleTimeout`][kwik-idle-server] | No. No pacer | No. The controller is [hard-coded][kwik-cc] to NewReno. A `FixedWindowCongestionController` class exists but is not selectable | NewReno |

### Stacks Not Exposing both initial_rtt and max_idle_timeout

The following stacks expose max_idle_timeout but not initial_rtt: the initial RTT is a constant in the code or is not part of the public API.

| QUIC stack | initial_rtt | max_idle_timeout | Open-loop rate-based congestion controller | Noop congestion controller | Congestion controllers implemented |
|---|---|---|---|---|---|
| [lsquic](https://github.com/litespeedtech/lsquic) (C lang) | No. Constant [`INITIAL_RTT`][lsquic-rtt] = 333 ms | [`lsquic_engine_settings.es_idle_timeout`][lsquic-idle], but the value is limited to a maximum of 600 seconds | Pacing rate cap: [`lsquic_conn_param.LSQCP_MAX_PACING_RATE`][lsquic-rate], set per connection with `lsquic_conn_set_param` | No. The controller is selected from a closed enum ([`lsquic_engine_settings.es_cc_algo`][lsquic-cc]) | CUBIC, BBRv1 (default), BBRv1-Copilot, BBRv3 |
| [Haskell quic](https://github.com/kazu-yamamoto/quic) (Haskell) | No. Constant [`kInitialRTT`][hs-rtt] = 333 ms | [`Parameters.maxIdleTimeout`][hs-idle] (exported by `Network.QUIC.Internal`) | No. No pacer | No. A single controller is hard-coded | NewReno |
| [picoquic](https://github.com/private-octopus/picoquic) (C lang) | No. Constant [`PICOQUIC_INITIAL_RTT`][pico-rtt] = 250 ms | `picoquic_tp_t.max_idle_timeout`, set with [`picoquic_set_default_idle_timeout`][pico-idle] | No | Not built in. However, a controller implementing the [`picoquic_congestion_algorithm_t`][pico-cc] interface is set with [`picoquic_set_default_congestion_algorithm`][pico-setcc] (the path state it updates is declared in the internal header) | NewReno (default), CUBIC, DCUBIC, Fast, BBRv3, BBRv1, Prague, C4 |
| [quic-go](https://github.com/quic-go/quic-go) (Go) | No. Constant [`DefaultInitialRTT`][quicgo-rtt] = 100 ms | [`Config.MaxIdleTimeout`][quicgo-idle] | No | No. A single controller is [hard-coded][quicgo-cc] | NewReno |
| AppleQuic (C, Objective-C, Swift; closed source, Network.framework) | No | [`NWProtocolQUIC.Options.idleTimeout`][apple-idle] | No | No | Not documented |

To contribute or send changes, please send email to [info@deepspaceip.net](mailto:info@deepspaceip.net) or submit and issue or PR against this repo.


[quinn-rtt]: https://docs.rs/quinn/latest/quinn/struct.TransportConfig.html#method.initial_rtt
[quinn-idle]: https://docs.rs/quinn/latest/quinn/struct.TransportConfig.html#method.max_idle_timeout
[quinn-rate]: https://github.com/quinn-rs/quinn/blob/3d5ea8ee5adf0fc14fe8b5128c125cdefe9a710b/quinn-proto/src/config/transport.rs#L257
[quinn-rate-pr]: https://github.com/quinn-rs/quinn/pull/2556
[quinn-controller]: https://docs.rs/quinn/latest/quinn/congestion/trait.Controller.html
[quinn-ccf]: https://docs.rs/quinn/latest/quinn/struct.TransportConfig.html#method.congestion_controller_factory
[cf-rtt]: https://docs.rs/quiche/latest/quiche/struct.Config.html#method.set_initial_rtt
[cf-rtt-pr]: https://github.com/cloudflare/quiche/pull/2053
[cf-idle]: https://docs.rs/quiche/latest/quiche/struct.Config.html#method.set_max_idle_timeout
[cf-rate]: https://docs.rs/quiche/latest/quiche/struct.Config.html#method.set_max_pacing_rate
[cf-unchecked]: https://docs.rs/quiche/latest/quiche/enum.CongestionControlAlgorithm.html#variant.CongestionWindowUnchecked
[g-rtt]: https://github.com/google/quiche/blob/5639b93c83ed61c191479116a19e5d24a9aefca1/quiche/quic/core/quic_sent_packet_manager.h#L513
[g-rtt-send]: https://github.com/google/quiche/blob/5639b93c83ed61c191479116a19e5d24a9aefca1/quiche/quic/core/quic_config.h#L372
[g-rtt-max]: https://github.com/google/quiche/blob/5639b93c83ed61c191479116a19e5d24a9aefca1/quiche/quic/core/quic_constants.h#L114
[g-idle]: https://github.com/google/quiche/blob/5639b93c83ed61c191479116a19e5d24a9aefca1/quiche/quic/core/quic_config.h#L306
[g-rate]: https://github.com/google/quiche/blob/5639b93c83ed61c191479116a19e5d24a9aefca1/quiche/quic/core/quic_connection.h#L617
[g-setalgo]: https://github.com/google/quiche/blob/5639b93c83ed61c191479116a19e5d24a9aefca1/quiche/quic/core/quic_sent_packet_manager.h#L478
[neqo-rtt]: https://github.com/mozilla/neqo/blob/75f77bc7f8f9b44c86a433221bafadc6e3bcb146/neqo-transport/src/connection/params.rs#L392
[neqo-rtt-pr]: https://github.com/mozilla/neqo/pull/2825
[neqo-idle]: https://github.com/mozilla/neqo/blob/75f77bc7f8f9b44c86a433221bafadc6e3bcb146/neqo-transport/src/connection/params.rs#L356
[swift-rtt]: https://github.com/deepspaceip/dipt-swift-network-evolution/blob/e29bb34c33815b328ef17403f24e326019c5aa9f/Sources/SwiftNetwork/Protocols/QUICConnectionProtocol.swift#L213
[swift-idle]: https://github.com/apple/swift-network-evolution/blob/35a86f9b773709bd92915675d794afd149577521/Sources/SwiftNetwork/Protocols/QUICConnectionProtocol.swift#L205
[aioquic-rtt]: https://github.com/aiortc/aioquic/blob/41bffc579169f40d1a722eb837d17e508aaea8c2/src/aioquic/quic/configuration.py#L146
[aioquic-idle]: https://aioquic.readthedocs.io/en/latest/quic.html#aioquic.quic.configuration.QuicConfiguration.idle_timeout
[aioquic-reg]: https://github.com/aiortc/aioquic/blob/41bffc579169f40d1a722eb837d17e508aaea8c2/src/aioquic/quic/congestion/base.py#L129
[aioquic-cc]: https://aioquic.readthedocs.io/en/latest/quic.html#aioquic.quic.configuration.QuicConfiguration.congestion_control_algorithm
[apple-idle]: https://developer.apple.com/documentation/network/nwprotocolquic/options/idletimeout
[haproxy-rtt-fe]: https://github.com/haproxy/haproxy/blob/00467fc902deb7503451147bf5affef9dc310fe2/doc/configuration.txt#L5618
[haproxy-rtt-be]: https://github.com/haproxy/haproxy/blob/00467fc902deb7503451147bf5affef9dc310fe2/doc/configuration.txt#L5617
[haproxy-rtt-commit]: https://github.com/haproxy/haproxy/commit/00467fc902deb7503451147bf5affef9dc310fe2
[haproxy-idle-fe]: https://docs.haproxy.org/dev/configuration.html#tune.quic.fe.max-idle-timeout
[haproxy-idle-be]: https://docs.haproxy.org/dev/configuration.html#tune.quic.be.max-idle-timeout
[haproxy-pacing]: https://docs.haproxy.org/dev/configuration.html#tune.quic.fe.tx.pacing
[haproxy-cc]: https://docs.haproxy.org/dev/configuration.html#5.1-quic-cc-algo
[hs-rtt]: https://github.com/kazu-yamamoto/quic/blob/fdc47b88d1f0b7a885ca48c7684ff12e275a00e4/Network/QUIC/Recovery/Types.hs#L152
[hs-idle]: https://hackage.haskell.org/package/quic/docs/Network-QUIC-Internal.html#v:maxIdleTimeout
[kwik-rtt]: https://github.com/ptrd/kwik/blob/b5109cf53e7181c590348d9655665cfed160e868/core/src/main/java/tech/kwik/core/QuicClientConnection.java#L151
[kwik-rtt-server]: https://github.com/ptrd/kwik/blob/b5109cf53e7181c590348d9655665cfed160e868/core/src/main/java/tech/kwik/core/server/impl/ServerConnectionConfigImpl.java#L105
[kwik-idle]: https://github.com/ptrd/kwik/blob/b5109cf53e7181c590348d9655665cfed160e868/core/src/main/java/tech/kwik/core/QuicClientConnection.java#L103
[kwik-idle-server]: https://github.com/ptrd/kwik/blob/b5109cf53e7181c590348d9655665cfed160e868/core/src/main/java/tech/kwik/core/server/ServerConnectionConfig.java#L45
[kwik-cc]: https://github.com/ptrd/kwik/blob/b5109cf53e7181c590348d9655665cfed160e868/core/src/main/java/tech/kwik/core/send/SenderImpl.java#L142
[lxq-rtt]: https://github.com/lxin/quic/blob/245432e1e4bce2d51a208a8e5751972b48ba81f5/modules/include/uapi/linux/quic.h#L117
[lxq-rtt-max]: https://github.com/lxin/quic/blob/245432e1e4bce2d51a208a8e5751972b48ba81f5/modules/net/quic/cong.h#L17
[lxq-rtt-pr]: https://github.com/lxin/quic/pull/135
[lxq-retry-pr]: https://github.com/lxin/quic/pull/136
[lxq-idle]: https://github.com/lxin/quic/blob/245432e1e4bce2d51a208a8e5751972b48ba81f5/modules/include/uapi/linux/quic.h#L104
[lxq-rate]: https://github.com/lxin/quic/blob/245432e1e4bce2d51a208a8e5751972b48ba81f5/modules/net/quic/outqueue.c#L841
[lxq-cc]: https://github.com/lxin/quic/blob/245432e1e4bce2d51a208a8e5751972b48ba81f5/modules/include/uapi/linux/quic.h#L137
[lsquic-rtt]: https://github.com/litespeedtech/lsquic/blob/80c24ededaf54f8172bcf189c2afb03144e8297c/src/liblsquic/lsquic_send_ctl.c#L71
[lsquic-idle]: https://github.com/litespeedtech/lsquic/blob/80c24ededaf54f8172bcf189c2afb03144e8297c/include/lsquic.h#L916
[lsquic-rate]: https://github.com/litespeedtech/lsquic/blob/80c24ededaf54f8172bcf189c2afb03144e8297c/include/lsquic.h#L2263
[lsquic-cc]: https://github.com/litespeedtech/lsquic/blob/80c24ededaf54f8172bcf189c2afb03144e8297c/include/lsquic.h#L780
[msquic-rtt]: https://github.com/microsoft/msquic/blob/ed230a9529367915c2750ec81b736f47cc17a320/docs/Settings.md#L43
[msquic-disc]: https://github.com/microsoft/msquic/blob/ed230a9529367915c2750ec81b736f47cc17a320/docs/Settings.md#L45
[msquic-idle]: https://github.com/microsoft/msquic/blob/ed230a9529367915c2750ec81b736f47cc17a320/docs/Settings.md#L31
[msquic-pacing]: https://github.com/microsoft/msquic/blob/ed230a9529367915c2750ec81b736f47cc17a320/docs/Settings.md#L54
[msquic-cc]: https://github.com/microsoft/msquic/blob/ed230a9529367915c2750ec81b736f47cc17a320/src/inc/msquic.h#L527
[mvfst-rtt]: https://github.com/meta/mvfst/blob/e686e7328f2824c8ede90bb43c346c978d609072/quic/state/TransportSettings.h#L363
[mvfst-idle]: https://github.com/meta/mvfst/blob/e686e7328f2824c8ede90bb43c346c978d609072/quic/state/TransportSettings.h#L257
[mvfst-idle-max]: https://github.com/meta/mvfst/blob/e686e7328f2824c8ede90bb43c346c978d609072/quic/QuicConstants.h#L620
[mvfst-rate]: https://github.com/meta/mvfst/blob/e686e7328f2824c8ede90bb43c346c978d609072/quic/api/QuicSocketLite.h#L871
[mvfst-none]: https://github.com/meta/mvfst/blob/e686e7328f2824c8ede90bb43c346c978d609072/quic/QuicConstants.h#L538
[mvfst-cc]: https://github.com/meta/mvfst/blob/e686e7328f2824c8ede90bb43c346c978d609072/quic/state/TransportSettings.h#L261
[ngtcp2-rtt]: https://nghttp2.org/ngtcp2/types.html#c.ngtcp2_settings.initial_rtt
[ngtcp2-idle]: https://nghttp2.org/ngtcp2/types.html#c.ngtcp2_transport_params.max_idle_timeout
[ngtcp2-cc]: https://nghttp2.org/ngtcp2/enums.html#c.ngtcp2_cc_algo
[nginx-rtt]: https://github.com/deepspaceip/dipt-nginx/blob/b61ea564323495d1b4cc08246f6078f7e515ca8c/src/http/v3/ngx_http_v3_module.c#L87
[nginx-rtt-pr]: https://github.com/nginx/nginx/pull/2104
[nginx-idle]: https://nginx.org/en/docs/http/ngx_http_core_module.html#keepalive_timeout
[nginx-cc]: https://github.com/nginx/nginx/blob/e76b6746c92d8b1167f361977032d123f8f92393/src/event/quic/ngx_event_quic_ack.c#L345
[pico-rtt]: https://github.com/private-octopus/picoquic/blob/95b6a14c60d32e3e8421f57a369510e2f83107a0/picoquic/picoquic_internal.h#L55
[pico-idle]: https://github.com/private-octopus/picoquic/blob/95b6a14c60d32e3e8421f57a369510e2f83107a0/picoquic/picoquic.h#L934
[pico-cc]: https://github.com/private-octopus/picoquic/blob/95b6a14c60d32e3e8421f57a369510e2f83107a0/picoquic/picoquic.h#L1880
[pico-setcc]: https://github.com/private-octopus/picoquic/blob/95b6a14c60d32e3e8421f57a369510e2f83107a0/picoquic/picoquic.h#L1903
[quicly-rtt]: https://github.com/h2o/quicly/blob/43918fe441c06516d8450d5143839bc80b7dc007/include/quicly/loss.h#L49
[quicly-idle]: https://github.com/h2o/quicly/blob/43918fe441c06516d8450d5143839bc80b7dc007/include/quicly.h#L234
[quicly-cc]: https://github.com/h2o/quicly/blob/43918fe441c06516d8450d5143839bc80b7dc007/include/quicly/cc.h#L81
[quicgo-rtt]: https://github.com/quic-go/quic-go/blob/ec52ba479e7a8ba9bbe3a5f122ddf63e6976caf6/internal/utils/rtt_stats.go#L18
[quicgo-idle]: https://pkg.go.dev/github.com/quic-go/quic-go#Config.MaxIdleTimeout
[quicgo-cc]: https://github.com/quic-go/quic-go/blob/ec52ba479e7a8ba9bbe3a5f122ddf63e6976caf6/internal/ackhandler/sent_packet_handler.go#L155
[s2n-rtt]: https://docs.rs/s2n-quic/latest/s2n_quic/provider/limits/struct.Limits.html#method.with_initial_round_trip_time
[s2n-idle]: https://docs.rs/s2n-quic/latest/s2n_quic/provider/limits/struct.Limits.html#method.with_max_idle_timeout
[s2n-trait]: https://docs.rs/s2n-quic-core/latest/s2n_quic_core/recovery/congestion_controller/trait.CongestionController.html
[s2n-setcc]: https://docs.rs/s2n-quic/latest/s2n_quic/server/struct.Builder.html#method.with_congestion_controller
[xquic-rtt]: https://github.com/alibaba/xquic/blob/453121e706dbf6f55dcc38281f7bd5e3a3ceba79/include/xquic/xquic.h#L1521
[xquic-idle]: https://github.com/alibaba/xquic/blob/453121e706dbf6f55dcc38281f7bd5e3a3ceba79/include/xquic/xquic.h#L1368
[xquic-pacing]: https://github.com/alibaba/xquic/blob/453121e706dbf6f55dcc38281f7bd5e3a3ceba79/include/xquic/xquic.h#L1348
[xquic-unlimited]: https://github.com/alibaba/xquic/blob/453121e706dbf6f55dcc38281f7bd5e3a3ceba79/include/xquic/xquic.h#L1046
[xquic-cc]: https://github.com/alibaba/xquic/blob/453121e706dbf6f55dcc38281f7bd5e3a3ceba79/include/xquic/xquic.h#L1352
