# SharkRF openSPOT HTTP API 1.0 (Draft)

## Modem Settings

### JSON Schema

```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "id": "srf-osp-net-api/modem-settings",
  "type": "object",
  "properties": {
    "mode": {
      "id": "srf-osp-net-api/modem-settings/mode",
      "type": "string",
      "enum": [
        "MODEM_MODE_IDLE",
        "MODEM_MODE_RAW",
        "MODEM_MODE_DMR",
        "MODEM_MODE_DSTAR",
        "MODEM_MODE_C4FM"
      ]
    },
    "submode": {
      "id": "srf-osp-net-api/modem-settings/submode",
      "type": "string",
      "enum": [
        "MODEM_SUBMODE_NONE",
        "MODEM_SUBMODE_DMR_HOTSPOT",
        "MODEM_SUBMODE_DMR_MS",
        "MODEM_SUBMODE_DMR_BS"
      ]
    },
    "modulation_mode": {
      "id": "srf-osp-net-api/modem-settings/modulation_mode",
      "type": "string",
      "enum": [
        "ADF7021_MODE_2FSK",
        "ADF7021_MODE_4FSK"
      ]
    },
    "rx_frequency": {
      "id": "srf-osp-net-api/modem-settings/rx_frequency",
      "type": "integer",
        "minimum": 1
    },
    "tx_frequency": {
      "id": "srf-osp-net-api/modem-settings/tx_frequency",
      "type": "integer",
      "minimum": 1
    },
    "bitrate": {
      "id": "srf-osp-net-api/modem-settings/bitrate",
      "type": "integer",
      "minimum": 1,
      "maximum": 65536
    },
    "inner_deviation_hz": {
      "id": "srf-osp-net-api/modem-settings/inner_deviation_hz",
      "type": "integer",
      "minimum": 1,
      "maximum": 65536
    },
    "tx_power_percent": {
      "id": "srf-osp-net-api/modem-settings/tx_power_percent",
      "type": "integer",
      "maximum": 100,
      "minimum": 0
    },
    "tdma_enabled": {
      "id": "srf-osp-net-api/modem-settings/tdma_enabled",
      "type": "boolean"
    },
    "auto_calibration": {
      "id": "srf-osp-net-api/modem-settings/auto_calibration",
      "type": "boolean"
    },
    "tdma_needed_sync_frames_for_tdma_channel_be_valid": {
      "id": "srf-osp-net-api/modem-settings/tdma_needed_sync_frames_for_tdma_channel_be_valid",
      "type": "integer",
      "multipleOf": 1,
      "maximum": 3,
      "minimum": 0
    },
    "tdma_pit_calibration_wait_for_packets_num": {
      "id": "srf-osp-net-api/modem-settings/tdma_pit_calibration_wait_for_packets_num",
      "type": "integer"
    },
    "tdma_pit_calibration_compensation_multiplier": {
      "id": "http://jsonschema.net/tdma_pit_calibration_compensation_multiplier",
      "type": "number"
    },
    "tdma_hang_time_in_ms": {
      "id": "http://jsonschema.net/tdma_hang_time_in_ms",
      "type": "integer"
    },
    "packet_size_in_bits": {
      "id": "http://jsonschema.net/packet_size_in_bits",
      "type": "integer"
    },
    "recalibrate_temp_diff_in_celsius": {
      "id": "http://jsonschema.net/recalibrate_temp_diff_in_celsius",
      "type": "integer"
    },
    "recalibrate_rf_ic_temp_diff_in_celsius": {
      "id": "http://jsonschema.net/recalibrate_rf_ic_temp_diff_in_celsius",
      "type": "integer"
    },
    "temp_read_interval_in_sec": {
      "id": "http://jsonschema.net/temp_read_interval_in_sec",
      "type": "integer"
    },
    "temp_read_delay_in_sec_after_sync_lost": {
      "id": "http://jsonschema.net/temp_read_delay_in_sec_after_sync_lost",
      "type": "integer"
    },
    "rssi_avg_sample_count": {
      "id": "http://jsonschema.net/rssi_avg_sample_count",
      "type": "integer"
    },
    "sync_words": {
      "id": "http://jsonschema.net/sync_words",
      "type": "array"
    },
    "sync_word_count": {
      "id": "http://jsonschema.net/sync_word_count",
      "type": "integer"
    },
    "sync_word_length_in_bits": {
      "id": "http://jsonschema.net/sync_word_length_in_bits",
      "type": "integer"
    },
    "sync_word_pos_in_packet_in_bits": {
      "id": "http://jsonschema.net/sync_word_pos_in_packet_in_bits",
      "type": "integer"
    },
    "dmr": {
      "id": "http://jsonschema.net/dmr",
      "type": "object",
      "properties": {
        "ts_repeat_enabled": {
          "id": "http://jsonschema.net/dmr/ts_repeat_enabled",
          "type": "boolean"
        },
        "cc": {
          "id": "http://jsonschema.net/dmr/cc",
          "type": "integer",
          "maximum": 15,
          "minimum": 0
        }
      }
    }
  }
}
```

### JSON Sample

```json
{
  "mode": "MODEM_MODE_DMR",
  "submode": "MODEM_SUBMODE_DMR_BS",
  "modulation_mode": "ADF7021_MODE_4FSK",
  "rx_frequency": 10,
  "tx_frequency": 10,
  "bitrate": 10,
  "inner_deviation_hz": 10,
  "tx_power_percent": 0,
  "tdma_enabled": true,
  "auto_calibration": true,
  "tdma_needed_sync_frames_for_tdma_channel_be_valid": 1,
  "tdma_pit_calibration_wait_for_packets_num": 2,
  "tdma_pit_calibration_compensation_multiplier": 1.2,
  "tdma_hang_time_in_ms": 10,
  "packet_size_in_bits": 288,
  "recalibrate_temp_diff_in_celsius": 10,
  "recalibrate_rf_ic_temp_diff_in_celsius": 10,
  "temp_read_interval_in_sec": 10,
  "temp_read_delay_in_sec_after_sync_lost": 10,
  "rssi_avg_sample_count": 5,
  "sync_words": [
    "modem_sync_t"
  ],
  "sync_word_count": 1,
  "sync_word_length_in_bits": 32,
  "sync_word_pos_in_packet_in_bits": 0,
  "dmr": {
    "ts_repeat_enabled": false,
    "cc": 1
  }
}
```