## NetService

Connects to an omicron input server instance to receive remote events.
### Generated events

The events depend on the remote services active on the input server. The only change is the
**service id** of the event, which is substituted with the local `NetService` service id.
This is done because in the local context, remote service ids have no meaning, so all events are marked as being originated from `NetService`.

### Configuration parameters

- `serverIP (string)`: the name or IP address of the input server (default: localhost)
- `msgPort (int)`: the TCP port to use for the initial handshake and reliable message passing (default: 27000)
- `dataPort (int)`: the UDP port to use for general event passing (default: 7000)