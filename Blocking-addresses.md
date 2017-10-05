# Why would you want to block an address?
Sometimes, there are malicious clients that are out to get you in one way or another. Some ways they can try to get you is by sending bad data to confuse the server, connecting and disconnecting rapidly, DOSing, etc. 

In JRakNet, the server is programmed to block address automatically under certain circumstances. One of the reasons an address can be blocked is by spamming the server with too many packets at once, causing it to be blocked for upwards to 15 minutes. You are able to block address yourself by using a few handy methods located in the `RakNetServer` class. There are also a few events listed in the `RakNetServerListener` which let you listen for an even related to address blocking.

# Blocking addresses yourself
In the `RakNetServer` class, there is only method required in order to block an address with the name of `blockAddress`.

| Parameters | Type         | Required | Definition |
| ---------  | ------------ | -------- | ---------- |
| `address`  | `InetAddress`| Yes      | The the address to block.
| `reason`   | `String`     | No       | The reason the address was blocked.
| `time`     | `long`       | Yes      | How long to block the address in milliseconds. To permanently block an address, use `BlockedAddress.PERMANENT_BLOCK`

In order to unblock an address, there is also only one method needed with the name of `unblockAddress`.

| Parameters | Type          | Required | Definition |
| ---------- | ------------- | -------- | ---------- |
| `address`  | `InetAddress` | Yes      | The address to unblock.

# Listening for address events
The `RakNetServerListener` has two methods related to address blocking. The first is `onAddressBlocked`, which is called when an address is blocked by the server.

| Parameters | Type          | Definition |
| ---------- | ------------- | ---------- |
| `address`  | `InetAddress` | The address that was blocked.
| `reason`   | `String`      | The reason the address was blocked.
| `time`     | `long`        | How long the address was blocked in milliseconds.

The next method is `onAddressUnblocked`, which is called when an address is unblocked by the server.

| Parameters | Type          | Definition |
| ---------- | ------------- | ---------- |
| `address`  | `InetAddress` | The address that was unblocked.
