This is the source code of the MMDVM firmware that supports the D-Star, DMR, System Fusion, P25, NXDN, POCSAG, and FM modes.

It can be used with the SXceiver Pi hat or similar running on a Raspberry Pi, the Pluto SDR, or the Lime SDR. All of the development work is done on a Pi 4 with an SXceiver Pi hat as there are reports of incompatibilities with the Pi 5. It uses the SoapySDR interface that can be found at https://sxceiver.com/

It connects to the MMDVM Host via a UDP link. The corresponding entries at the host end are:

    [Modem]
    Protocol=udp
    ModemAddress=127.0.0.1
    ModemPort=3334
    LocalAddress=127.0.0.1
    LocalPort=3335

This software is licenced under the GPL v2 and is primarily intended for amateur and educational use.

SX1255 gain stages
----

When `Type=sx`, the SX1255 analog gain stages can be configured explicitly:

```
RxLNAGain=36
RxPGAGain=14
TxDACGain=3
TxMixerGain=28
```

The RX pair and TX pair are independently optional, but both values in a pair
must be specified together. An omitted pair continues to use the aggregate
`RxGain` or `TxGain` setting, preserving compatibility with existing
configurations. Named settings are ignored for other SDR types, which continue
to use aggregate gains.

SoapySX reports the following stage ranges. Requested values are quantized by
the driver to settings supported by the SX1255, and MMDVM-IQ logs the values
actually applied:

| Stage | Range | Nominal step |
|---|---:|---:|
| RX LNA | 0–48 dB | 6 dB |
| RX PGA | 0–30 dB | 2 dB |
| TX DAC | 0–9 dB | 3 dB |
| TX mixer | 0–30 dB | 2 dB |
