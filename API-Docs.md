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
> searchKeyword?: string;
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
#### [POST] /map
> Request
> ```
> wallpaperId: number;
> floorId: number;
> title: string;
> objects: {
>   id: number;
>   xLocation: number;
>   yLocation: number;
>   link: string;
>   color: string;
>   direction: string;
> }[];
> cats: {
>   id: number;
>   x_location: number;
>   y_location: number;
>   name: string;
> }[];
> ```
> Response
> ```
> mapId: number;
> ```
> Error Message
> ```
> ```
***

### Object
#### [GET] /object
> Request
> ```
> objectId: number;
> ```
> Response
> ```
> objectId: number;
> colors: string[];
> directions: ("left" | "front" | "right")[]
> ```
> Error Message
> ```
> ```
***
#### [GET] /object/list
> Request
> ```
> searchKeyword?: string;
> category?: string;
> limit: number;
> lastMapId: number;
> ```
> Response
> ```
> totalCount: number;
> objects: {
>   objectId: number;
>   imageUrl: string;
>   name: string;
> }[];
> ```
> Error Message
> ```
> NOT_FOUND_SEARCH_RESULT: 검색 결과가 없음
> INVALID_LAST_MAP_ID: 유효하지 않는 lastMapId
> ```
***