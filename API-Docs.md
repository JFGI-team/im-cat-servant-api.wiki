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

#### [GET] /user/map/list
> Request
> ```
> limit: number;
> lastMapId?: number;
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
> NOT_FOUND_MAP: 맵이 존재하지 않음
> INVALID_LAST_MAP_ID : 유효하지 않는 lastMapId 
> ```
***

### Map
#### [GET] /map/list
> Request
> ```
> searchKeyword?: string;
> limit: number;
> lastMapId?: number;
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
> description?: string:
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

#### [GET] /map/profile
> Request
> ```
> mapId: number;
> ```
> Response
> ```
> mapId: number;
> ```
> Error Message
> ```
> NOT_FOUND: 요청한 프로필이 존재하지 않음
> ```
***
#### [POST] /map/profile
> Request
> ```
> title: string;
> description?: string
> ```
> Response
> ```
> mapId: number;
> ```
> Error Message
> ```
> ```
***

#### [PUT] /map/profile
> Request
> ```
> mapId: number;
> ```
> Response
> ```
> UPDATE_SUCCESS: 프로필 업데이트 성공
> ```
> Error Message
> ```
> NOT_FOUND_PROFILE: 업데이트할 프로필이 존재하지 않음
> NO_PERMISSION: 프로필 업데이트 권한이 없음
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
> lastMapId?: number;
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

#### [GET] /object/cat
> Request
> ```
> mapId: number;
> ```
> Response
> ```
> catId: number;
> imageUrl: string;
> ```
> Error Message
> ```
> NOT_FOUND_MAP: 맵이 존재하지 않음
> NO_PERMISSION: 맵에 대한 고양이 뽑기 권한이 없음
> ALL_PICKED: 3마리를 모두 뽑음
> ```
***

#### [GET] /object/cat/list
> Request
> ```
> mapId: number;
> ```
> Response
> ```
> cats: {
>   catId: number;
>   catName: number;
>   imageUrl: number;
>   isMain: 'T' | 'F';
> }[];
> ```
> Error Message
> ```
> NO_PERMISSION: 맵에 대한 고양이 조회 권한이 없음
> ```
***

#### [PUT] /object/cat/head
> Request
> ```
> mapId: number;
> catId: number;
> ```
> Response
> ```
> UPDATE_SUCCESS: 업데이트 성공
> ```
> Error Message
> ```
> NOT_FOUND: 맵 or 고양이를 찾을 수 없음
> NO_PERMISSION: 맵에 대한 대표 고양이 설정 권한이 없음
> ALREADY_SET_HEAD: 이미 대표 고양이로 설정 되어있음
> ```
***

### upload
#### [POST] /upload
> Request
> ```
> image: file;
> ```
> Response
> ```
> url: string;
> ```
> Error Message
> ```
> ```
***