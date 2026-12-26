# tcpmesh-card

A Home Assistant dashboard card that shows the connections from one site to its
peers, using the entities published by
[tcpmesh](https://github.com/mayberryjp/tcpmesh).

Each card explicitly maps its peers to Home Assistant entity IDs, so sites can
have different peers or entity naming conventions. It has no additional
custom-card dependencies.

## Installation

### HACS

1. In HACS, open the three-dot menu, select **Custom repositories**, and add
   `https://github.com/mayberryjp/tcpmesh-card` as a **Dashboard** repository.
2. Find **TCP Mesh Card** in HACS and select **Download**. HACS normally adds
   the resource automatically; if it does not, add
   `/hacsfiles/tcpmesh-card/tcpmesh-card.js` as a JavaScript module in
   **Settings → Dashboards → Resources**. Remove any older resource for this
   card to avoid loading it twice.
3. Add a manual dashboard card using
   [the Office example](tcpmesh-card.example.yaml), and change the site, peers,
   and entity IDs for your Home Assistant instance.

After an update is pushed, let HACS detect it or select **Update information**,
then download or **Redownload** the updated version and reload the dashboard.
Updating information alone does not download the card. If releases exist, select
the default branch when you need changes newer than the latest release.

### Manual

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
| `history_hours` | No | Hours shown in the connection history bars, from 1 to 168. Default 24; `0` hides them. |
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

## Connection history

One bar per peer shows when it was connected (green), disconnected (red), or
unknown (gray). Hover over a segment to see its time range. Very short drops are
drawn at least 2 pixels wide so they stay visible.

History comes from the Home Assistant recorder, so connection entities must not
be excluded from it, and the period is limited by how long it keeps data (10
days by default).

## Tests

```sh
node --test tests/test_tcpmesh_card.cjs
```
