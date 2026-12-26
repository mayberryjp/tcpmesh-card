# tcpmesh-card

A Home Assistant dashboard card that shows the connections from one site to its
peers, using the entities published by
[tcpmesh](https://github.com/mayberryjp/tcpmesh).

Each card explicitly maps its peers to Home Assistant entity IDs, so sites can
have different peers or entity naming conventions. It has no additional
custom-card dependencies.

## Installation

1. Copy `tcpmesh-card.js` to the Home Assistant configuration directory as
   `www/tcpmesh-card.js`.
2. In **Settings → Dashboards → Resources**, add `/local/tcpmesh-card.js` as a
   JavaScript module.
3. Add a manual dashboard card using
   [the Office example](tcpmesh-card.example.yaml), and change the site, peers,
   and entity IDs for your Home Assistant instance.

## Configuration

| Option | Required | Description |
| --- | --- | --- |
| `site` | Yes | Name of the local site. |
| `peers` | Yes | List of peers to display. |
| `peers[].name` | Yes | Peer name shown on the card. |
| `peers[].connection` | Yes | Connectivity `binary_sensor` entity. |
| `peers[].latency` | No | Latency `sensor` entity, in milliseconds. |
| `peers[].disconnects` | No | Disconnect count `sensor` entity. |

```yaml
type: custom:tcpmesh-card
site: Farm
peers:
  - name: Office
    connection: binary_sensor.connection_from_farm_to_office
    latency: sensor.latency_from_farm_to_office
    disconnects: sensor.disconnects_from_farm_to_office
```

Missing or unavailable connection entities appear as unknown, not connected.
Missing entity IDs are reported on the card. Latency summaries use available
readings from connected peers only; a disconnect total is marked partial when
not every peer has a valid count. Disconnect counts reset when the tcpmesh
daemon restarts.

## Tests

```sh
node --test tests/test_tcpmesh_card.cjs
```
