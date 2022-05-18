# Drawing-Image Server
사용자가 편집한 차트 이미지를 저장하고 불러올 수 있는 기능을 제공하는 서버입니다.

# REST API

URI : `GET` / drawing / uploadImage

Parameters
| name | type | Description | Default |
|:---|:---:|:---:|:---:|
| `image` |File|업로드할 이미지파일||
| `userId` |String|해당 유저 아이디||
| `time` |String|차트 시간||
| `coin` |String|해당 차트의 코인명||

Responses
<pre>
{
    "status": "ok",
    "message": {
        "image": "https://bucket.s3.ap-northeast-2.amazonaws.com/94ccb1ac-f2eb-4b20-976b-6aa749b47a87highjpg.jpeg",
        "time": "1652687706",
        "userId": "filetest",
        "coin": "XRP"
    }
}
</pre>

