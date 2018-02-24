### Request
`GET /api/boards/<id>/`  

### Sample Response
```json
HTTP 200 OK
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": "5a9040cf86f14a01b0824029",
    "title": "General",
    "description": "Lorem ipsum dolor sit amet, consectetur adipisicing elit.",
    "threads": [
        {
            "id": "5a9080e054c326c375927c67",
            "board": "<LazyReference(<class 'api.models.BoardModel.Board'>, ObjectId('5a9040cf86f14a01b0824029'))>",
            "title": "Hello World!",
            "content": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Maecenas tempor sapien at leo sollicitudin, sed rhoncus justo lacinia. Sed ullamcorper porttitor massa, feugiat maximus dolor porta in.",
            "author": "<LazyReference(<class 'api.models.UserModel.User'>, ObjectId('5a906dd954c32647b599ee0b'))>",
            "date_created": "2018-02-23T16:00:16.214000Z",
            "date_updated": "2018-02-23T16:00:16.214000Z",
            "deleted": false,
            "ip": "127.0.0.1"
        },
        {
            "id": "5a90a13357b5761c84a2c60e",
            "board": "<LazyReference(<class 'api.models.BoardModel.Board'>, ObjectId('5a9040cf86f14a01b0824029'))>",
            "title": "Test post please ignore",
            "content": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec consequat suscipit auctor. Fusce sit amet metus auctor, mattis neque a, cursus nisl. Etiam eget convallis mi.",
            "author": "<LazyReference(<class 'api.models.UserModel.User'>, ObjectId('5a906dd954c32647b599ee0b'))>",
            "date_created": "2018-02-23T18:18:11.869000Z",
            "date_updated": "2018-02-23T18:18:11.869000Z",
            "deleted": false,
            "ip": "127.0.0.1"
        },
        {
            "id": "5a90dce254c3262d5ddc042c",
            "board": "<LazyReference(<class 'api.models.BoardModel.Board'>, ObjectId('5a9040cf86f14a01b0824029'))>",
            "title": "Another Post",
            "content": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec consequat suscipit auctor. Fusce sit amet metus auctor, mattis neque a, cursus nisl. Etiam eget convallis mi.",
            "author": "<LazyReference(<class 'api.models.UserModel.User'>, ObjectId('5a906dd954c32647b599ee0b'))>",
            "date_created": "2018-02-23T22:32:50.304000Z",
            "date_updated": "2018-02-23T22:32:50.304000Z",
            "deleted": false,
            "ip": "127.0.0.1"
        }
    ]
}
```