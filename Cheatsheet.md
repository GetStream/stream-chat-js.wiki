### How to check if distinct channel exist between two or more (fixed number) of users

```js
// Check if the channel already exists.
const channels = await chatClient.queryChannels({
    distinct: true,
    members: ['vishal', 'neil'],
});
if (channels.length === 1) {
    // Channel already exist
} else {
    // Channel doesn't exist.
}
```

### Whats the difference between `client.connectUser` and `client.setUser`?

`client.setUser` is a deprecated version of `client.connectUser` or setUser is precursor of connectUser. This change was introduced in [2.10.0](https://github.com/GetStream/stream-chat-js/blob/master/CHANGELOG.md#december-21-2020---2100) since connectUser better defines the job of this function.

`client.setUser` has been deprecated, so please use `client.connectUser` instead.

-- more things coming