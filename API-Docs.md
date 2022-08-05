### User
#### [POST] /user/login
> Request
> ```
> id: number;
> password: string;
> ```
> Response
> ```
> token: string;
> ```
> Error Message
> ```
> LOGIN_FAIL: 로그인 실패
> ```
***

### Map
#### [GET] /map/list
> Request
> ```
> searchKeyword: string;
> limit: number;
> lastMapId: number;
> ```
> Response
> ```
> totalCount: number;
> maps: {
>   mapId: number;
>   title: string;
>   userId: number;
>   nickname: string;
>   previewImageUrl: string;
> }[];
> ```
> Error Message
> ```
> NOT_FOUND_SEARCH_RESULT: 키워드 검색 결과가 없음
> INVALID_LAST_MAP_ID : 유효하지 않는 lastMapId 
> ```
***

### Object
