Your backend service if it returns primitive response(only string, number etc.), you can use like this.

*** https://hwasampleapi.firebaseio.com/dogs/0/code.json


```dart
  final response = await networkManager.send<EmptyModel, EmptyModel>('/dogs/0/code.json',
        parseModel: EmptyModel(), method: RequestType.GET);
```