# API

## 시작페이지

- 없음

## 회원가입

- 아이디, 닉네임, 비밀번호, 프로필사진
- Method : POST
- Url : /signup

```jsx
req: {
    email: String,
    nickname: String,
    password: String,
    profile: String
}

res:  {
    id: Number,
    email: String,
    nickname: String,
    profile: String
}

err: 409 conflict {
    message: '이미 존재하는 아이디 || 닉네임 입니다.'
}
```

## 로그인

- 아이디, 비밀번호
- Method : POST
- Url : /signin

```jsx
req: {
    email: String,
    password: String,
}

res: {
    accessToken: String,
    user: {
        id: Number,
        email: String,
        nickname: String,
        profile: String,
        following: Number,
        follower: Number
    }
}

err: 403 Forbidden {
    message: '잘못된 비밀번호입니다.'
}

err: 404 {
    message: '존재하지 않는 아이디입니다.'
}
```

## 메인 페이지

- 게시물 리스트
- Method: GET
- Url: /getpost?id={userId}&cursor={cursor}
- cursor 값 마지막 post의 id

```jsx
res: {
    posts: [
        {
            id: Number,
            content: String,
            files: [
                file: String,
            ],
            user: {
                id: Number,
                nickname: String,
                profile: String,
            },
            comments: [
                {
                    id: Number,
                    content: String,
                    user: {
                        id: Number,
                        nickname: String,
                        profile: String,
                    },
                    likes: [
                        {
                            id: Number,
                            postId: Number, // Null
                            commentId: Number,
                            userId: Number,
                        },
                    ]
                }
            ],
            likes: [
                {
                    id: Number,
                    postId: Number,
                    commentId: Number, // Null
                    userId: Number,
                },
            ]
        },
    ]
		// posts.length === 5
}
```

- 게시글 작성
- Method: POST
- Url: /post

```jsx
req: {
		headers: {
        Authorization: `Bearer ${AccessToken}`
    },
    body: {
        content: String,
				files: [
		        file,
		    ],
    }
}

res: {
    id
}

err: 401 unauthorized {
    message: 'unauthorized'
}
```

- 게시글 수정
- Method: PUT
- Url: /post/{id}

```jsx
req: {
		headers: {
        Authorization: `Bearer ${AccessToken}`
    },
    body: {
        content: String,
				files: [
		        file,
		    ],
    }
}

res: {
    id
}

err: 401 unauthorized {
    message: 'unauthorized'
}

err: 404 Not Found {
		message: '존재하지 않는 게시글입니다'
}
```

- 게시글 삭제
- Method: DELETE
- Url: /post/{id}

```jsx
req: {
		headers: {
        Authorization: `Bearer ${AccessToken}`
    },
}

res: 204 No content

err: 401 unauthorized {
    message: 'unauthorized'
}

err: 404 Not Found {
    message: '존재하지 않는 게시글입니다.'
}
```

## 게시글 페이지

- 게시글 클릭시
- Method: GET
- Url: /post/{id}

```jsx
res: {
//    post: {
        id: Number,
        content: String,
        files: [
            file: String,
        ],
        user: {
            id: Number,
            nickname: String,
            profile: String,
        },
        comments: [
            {
                id: Number,
                content: String,
                user: {
                    id: Number,
                    nickname: String,
                    profile: String,
                },
                likes: [
                    {
                        id: Number,
                        postId: Number, // Null
                        commentId: Number,
                        userId: Number,
                    },
                ]
            }
        ],
        likes: [
            {
                id: Number,
                postId: Number,
                commentId: Number, // Null
                userId: Number,
            },
        ]
//    }
}

err: 404 Not Found {
    message: '존재하지 않는 게시글입니다.'
}
```

- 댓글 달기
- Method: POST
- Url: /post/{id}/comment

```jsx
req: {
    headers: {
        Authorization: `Bearer ${AccessToken}`
    },
    body: {
        content: String,
    }
}

res: {
    id: Number
}

err: 401 unauthorized {
    message: 'unauthorized'
}

err: 404 Not Found {
    message: '존재하지 않는 게시글입니다.'
}
```

- 댓글 수정
- Method: PUT
- Url: /post/{postId}/comment/{commentId}

```jsx
req: {
    headers: {
        Authorization: `Bearer ${AccessToken}`
    },
    body: {
        content: String,
    }
}

res: {
    id: Number
}

err: 401 unauthorized {
    message: 'unauthorized'
}

err: 404 Not Found {
    message: '존재하지 않는 댓글입니다.'
}
```

- 댓글 삭제
- Method: DELETE
- Url: /post/{postId}/comment/{commentId}

```jsx
req: {
    headers: {
        Authorization: `Bearer ${AccessToken}`
    },
}

res: 204 No content

err: 401 unauthorized {
    message: 'unauthorized'
}

err: 404 Not Found {
    message: '존재하지 않는 댓글입니다.'
}
```

- 좋아요
- Method: POST
- Url: /likes

```jsx
req: {
    headers: {
        Authorization: `Bearer ${AccessToken}`
    },
    body: {
        postId: Number | null,
        commentId: Number | null,
				isPlus: Boolean
    }
}

res: 204 No content

err: 401

err: 404 {
    message: '존재하지 않는 게시글 || 댓글 입니다.'
}
```

## 유저 페이지

- 사용자 정보 받아오기
- Method: GET
- Url: /user?id={userId}&cursor={cursor}
- cursor 값 마지막 post의 ids

```jsx
req: {
    headers: {
        Authorization: `Bearer ${accessToken}`
    },
}

res: {
		user: {
        id: Number,
        email: String,
        nickname: String,
        profile: String,
        following: Number,
        follower: Number
    },
		count: Number,
    posts: [
        {
            id: Number,
            content: String,
            files: [
                file: String,
            ],
            user: {
                id: Number,
                nickname: String,
                profile: String,
            },
            comments: [
                {
                    id: Number,
                    content: String,
                    user: {
                        id: Number,
                        nickname: String,
                        profile: String,
                    },
                    likes: [
                        {
                            id: Number,
                            postId: Number, // Null
                            commentId: Number,
                            userId: Number,
                        },
                    ]
                }
            ],
            likes: [
                {
                    id: Number,
                    postId: Number,
                    commentId: Number, // Null
                    userId: Number,
                },
            ]
        },
    ]
		// posts.length === 5
}

err: 401

err: 404 {
    message: '존재하지 않는 유저 입니다.'
}
```

- 팔로우하기
- Method: POST
- Url: /follow

```jsx
req: {
    headers: {
        Authorization: `Bearer ${AccessToken}`
    },
    body: {
        userId: Number | null, // 나아님 상대방임
				isPlus: Boolean
    }
}

res: {
		id: Number, -> 누구 id?, 일단 상대 id 반환 하도록함 
}

err: 401

err: 404 {
    message: '존재하지 않는 유저 입니다.'
}
```

- 팔로잉 리스트 받기
- Method: GET
- url: /following?id={userId}&cursor={cursor}
- cursor 값 마지막 유저의 id

```jsx
req: {
    headers: {
        Authorization: `Bearer ${AccessToken}`
    },
}

res: {
    user: [
        {
            id: Number,
            nickname: String,
            profile: String,
        }
    ]
    // user.length === 15
}

err: 401

err: 404 {
    message: '존재하지 않는 유저 입니다.'
}
```

- 팔로워 리스트 받기
- Method: GET
- url: /follower?id={userId}&cursor={cursor}
- cursor 값 마지막 유저의 id

```jsx
req: {
    headers: {
        Authorization: `Bearer ${AccessToken}`
    },
}

res: {
    user: [
        {
            id: Number,
            nickname: String,
            profile: String,
        }
    ]
    // user.length === 15
}
err: 401

err: 404 {
    message: '존재하지 않는 유저 입니다.'
}
```

- 유저 정보 수정
- Method: PUT
- Url: /user/me

```jsx
req: {
    headers: {
        Authorization: `Bearer ${AccessToken}`
    },
		body: {
        nickname: String,
        profile: String,
        oldPassword: String,
        newPassword: String,
    }
}

res: {
		id: Number,
}

err: 401

err: 404 {
		message: '존재하지 않는 유저입니다.'
}

err: 409 conflict {
    message: '이미 존재하는 닉네임 입니다.'
}
```

- 유저 삭제
- Method: DELETE
- Url: /user/me

```jsx
req: {
    headers: {
        Authorization: `Bearer ${AccessToken}`
    },
}

res: 204 No content

err: 401

err: 404 {
		message: '존재하지 않는 유저입니다.'
}
```

- 게시글 검색
- Method: GET
- Url: post/search?query={query}&cursor={cursor}

```jsx
res: {
    posts: [
        {
            id: Number,
            content: String,
            files: [
                file: String,
            ],
            user: {
                id: Number,
                nickname: String,
                profile: String,
            },
            comments: [
                {
                    id: Number,
                    content: String,
                    user: {
                        id: Number,
                        nickname: String,
                        profile: String,
                    },
                    likes: [
                        {
                            id: Number,
                            postId: Number, // Null
                            commentId: Number,
                            userId: Number,
                        },
                    ]
                }
            ],
            likes: [
                {
                    id: Number,
                    postId: Number,
                    commentId: Number, // Null
                    userId: Number,
                },
            ]
        },
    ]
		// posts.length === 5
}
```

- 유저 검색
- Method: GET
- Url: user/search?query={query}&cursor={cursor}

```jsx
res: {
    user: [
        {
            id: Number,
            nickname: String,
            profile: String,
	      }
    ]
    // user.length === 15
}
```

## URL 생성

- 다이렉트로 업로드 하는 url 생성(makeup)
- Method : POST
- Url : /geturl/makeup

```cpp
req : {
		files : [
				path : String, // uuid/source/source.png
				path : String  // uuid/target/target.png
		]
}

res : {
		urls : [
				path : String
		]
}
```

- 다이렉트로 업로드 하는 url 생성(게시물, 프로필 등)
- Method : POST
- Url : /geturl

```cpp
req : {
		files : [
				path : String, // uuid/filename
		]
}

res : {
		urls : [
				path : String
		]
}
```

- 생성된 url로 파일 업로드
- Method : PUT
- Url : 받은 url

```cpp
req : {
		file : file
}

res -> S3에서 주는거
```

- 합성 결과 받기
- Method : GET
- Url : /result/{uuid}

```cpp
res : {
		path : String
}

err: 400 {
		message: '이미지에 얼굴이 없습니다.'
}

err : 403 {
	message : "Blocked by CORS policy"
}
```