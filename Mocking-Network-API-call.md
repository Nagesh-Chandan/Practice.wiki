Original post:  https://www.swiftbysundell.com/posts/mocking-in-swift
### Complete mocking
Let's instead use complete mocking, which means that we'll replace the entire URLSession class with a completely mocked implementation. To do that, we can't subclass URLSession like we did when creating our partial mock, and instead, we'll abstract the APIs we need from it into a protocol:
```swift
protocol NetworkSession {
    func loadData(from url: URL,
                  completionHandler: @escaping (Data?, Error?) -> Void)
}
```
Which we then make URLSession conform to by using an extension:
```swift
extension URLSession: NetworkSession {
    func loadData(from url: URL,
                  completionHandler: @escaping (Data?, Error?) -> Void) {
        let task = dataTask(with: url) { (data, _, error) in
            completionHandler(data, error)
        }

        task.resume()
    }
}
```
Finally, we'll make NetworkManager accept an object conforming to NetworkSession in its initializer, instead of a URLSession instance:
```swift
class NetworkManager {
    private let session: NetworkSession

    init(session: NetworkSession = URLSession.shared) {
        self.session = session
    }

    func loadData(from url: URL,
                  completionHandler: @escaping (NetworkResult) -> Void) {
        session.loadData(from: url) { data, error in
            let result = data.map(NetworkResult.success) ?? .failure(error)
            completionHandler(result)
        }
    }
}
```
The big benefit of using complete mocking, is that we can now much easier create a mock for our tests, by simply implementing the NetworkSession protocol:
```swift
class NetworkSessionMock: NetworkSession {
    var data: Data?
    var error: Error?

    func loadData(from url: URL,
                  completionHandler: @escaping (Data?, Error?) -> Void) {
        completionHandler(data, error)
    }
}
No assumptions are made about the internals of URLSession, and we now have a much more stronger API contract between NetworkManager and its underlying session as well 👍.
```

