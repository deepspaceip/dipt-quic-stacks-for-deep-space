# QUIC Stacks for Deep Space

QUIC can not be used as is for deep space use case. The stack needs to be configured with the right knobs. This document list some QUIC stacks and their readiness for having the right knobs. Most QUIC stacks have plenty of options for configuration, but sometimes lacks some to be exposed. QUIC profiling for deep space is discussed in details in [draft-ietf-tiptop-quic-profile](https://datatracker.ietf.org/doc/draft-ietf-tiptop-quic-profile/). An exhaustive [list of QUIC stacks](https://github.com/quicwg/quicwg.github.io/blob/main/implementations.md) is available as well as an [interoperability table](https://interop.seemann.io).

## Required Configuration Options
The following are the key required configuration options that should be exposed in the API of the QUIC stack:
* initial_rtt: sets the expected RTT of the connection at start
* max_idle_timeout: sets the duration when if the other peer has not sent anything, it closes the connection
* congestion controller: on Internet, congestion controller have fast closed loop to react to congestion. In deep space, with seconds, minutes or hours of delay, closed loop can't be achieved. However, in deep space, orchestration enables trafic engineering to (tentatively) avoid congestion. So in deep space, an open-loop rate-based controller or similar is more appropriate.

There are many other options to configure but the listed ones above are the most important. 

## Deep Space Readiness of some QUIC Stacks

The table reflects the main branch of each stack as of the time of the commit. We have contributed the PR for Quinn rate-based controller, the initial_rtt exposed API knob for both Cloudflare Quiche and Mozilla Neqo. When a fork was needed to add a feature and the core has not been merged to the upstream repo, the fork in [github.com/deepspaceip](https://github.com/deepspaceip) is linked.

| QUIC stack | initial_rtt | max_idle_timeout | Open-loop rate-based congestion controller | Noop congestion controller | Congestion controllers implemented |
|---|---|---|---|---|---|
| [Quinn](https://github.com/quinn-rs/quinn) (Rust) | [`TransportConfig.initial_rtt`][quinn-rtt] | [`TransportConfig.max_idle_timeout`][quinn-idle] | Sending rate cap: [`TransportConfig.max_outgoing_bytes_per_second`][quinn-rate] | Not built in. However, a controller implementing the public [`Controller`][quinn-controller] trait is set with [`TransportConfig.congestion_controller_factory`][quinn-ccf], and a `NoCC` controller is implemented in [dipt-quic-workbench](https://github.com/deepspaceip/dipt-quic-workbench/blob/main/quinn-workbench/src/quinn_extensions/no_cc.rs) | NewReno, CUBIC (default), BBRv3 is proposed in [quinn-rs/quinn#2481](https://github.com/quinn-rs/quinn/pull/2481) (open) |
| [Cloudflare quiche](https://github.com/cloudflare/quiche) (Rust) | [`Config.set_initial_rtt`][cf-rtt] | [`Config.set_max_idle_timeout`][cf-idle] | Pacing rate cap: [`Config.set_max_pacing_rate`][cf-rate] | [`CongestionControlAlgorithm.CongestionWindowUnchecked`][cf-unchecked] Fork: [deepspaceip/deepspace-quiche](https://github.com/deepspaceip/deepspace-quiche) adds a [`nocc`](https://github.com/deepspaceip/deepspace-quiche/blob/master/quiche/src/recovery/congestion/nocc.rs) controller | Reno, CUBIC (default), BBRv2 |
| [Google QUICHE](https://github.com/google/quiche) (C++) | [`QuicSentPacketManager.SetInitialRtt`][g-rtt] and [`QuicConfig.SetInitialRoundTripTimeUsToSend`][g-rtt-send], but the value is clamped to a maximum of 1 second ([`kMaxInitialRoundTripTimeUs`][g-rtt-max]) | [`QuicConfig.SetIdleNetworkTimeout`][g-idle] | Pacing rate cap: [`QuicConnection.SetMaxPacingRate`][g-rate] | No. A custom `SendAlgorithmInterface` can be installed with [`QuicSentPacketManager.SetSendAlgorithm`][g-setalgo] | Reno, CUBIC, BBRv1, BBRv2, BBRv3, Prague (L4S) |
| [Mozilla Neqo](https://github.com/mozilla/neqo) (Rust) | [`ConnectionParameters.initial_rtt`][neqo-rtt] | [`ConnectionParameters.idle_timeout`][neqo-idle] | No. Pacing can only be turned on or off | No. The controller is selected from a closed enum | NewReno, CUBIC (default) |
| [Apple Swift Network Evolution](https://github.com/apple/swift-network-evolution) (Swift) | Fork: [deepspaceip/dipt-swift-network-evolution](https://github.com/deepspaceip/dipt-swift-network-evolution/tree/initialRTTAPI) (branch `initialRTTAPI`) adds [`QUICConnectionOptions.initialRTT`][swift-rtt] | [`QUICConnectionOptions.idleTimeout`][swift-idle] | No | No | CUBIC (default), LEDBAT, Prague (L4S) |

[quinn-rtt]: https://docs.rs/quinn/latest/quinn/struct.TransportConfig.html#method.initial_rtt
[quinn-idle]: https://docs.rs/quinn/latest/quinn/struct.TransportConfig.html#method.max_idle_timeout
[quinn-rate]: https://github.com/quinn-rs/quinn/blob/3d5ea8ee5adf0fc14fe8b5128c125cdefe9a710b/quinn-proto/src/config/transport.rs#L257
[quinn-controller]: https://docs.rs/quinn/latest/quinn/congestion/trait.Controller.html
[quinn-ccf]: https://docs.rs/quinn/latest/quinn/struct.TransportConfig.html#method.congestion_controller_factory
[cf-rtt]: https://docs.rs/quiche/latest/quiche/struct.Config.html#method.set_initial_rtt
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
[neqo-idle]: https://github.com/mozilla/neqo/blob/75f77bc7f8f9b44c86a433221bafadc6e3bcb146/neqo-transport/src/connection/params.rs#L356
[swift-rtt]: https://github.com/deepspaceip/dipt-swift-network-evolution/blob/e29bb34c33815b328ef17403f24e326019c5aa9f/Sources/SwiftNetwork/Protocols/QUICConnectionProtocol.swift#L213
[swift-idle]: https://github.com/apple/swift-network-evolution/blob/35a86f9b773709bd92915675d794afd149577521/Sources/SwiftNetwork/Protocols/QUICConnectionProtocol.swift#L205
