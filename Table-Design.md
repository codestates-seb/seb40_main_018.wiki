# 테이블 명세서

## MEMBER

| 컬럼명 | 타입 및 길이 | Not null | PK | FK | UNIQUE | 기본값 | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MEMBER_ID | bigint | Y | Y |  |  |  |  |
| PASSWORD | varchar(255) | Y |  |  |  |  |  |
| EMAIL | varchar(20) | Y |  |  | Y |  |  |
| NAME | varchar(255) | Y |  |  | Y |  |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |

## DIARY

| 컬럼명 | 타입 및 길이 | Not null | PK | FK | UNIQUE | 기본값 | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DIARY_ID | bigint | Y | Y |  |  |  |  |
| IMAGE | BLOB | N |  |  |  |  |  |
| TITLE | varchar(50) | Y |  |  |  |  |  |
| CONTENT | text | Y |  |  |  |  |  |
| WETHER | bigint | Y |  |  |  |  |  |
| COST | bigint | N |  |  |  |  |  |
| DIARY_TAG_ID | bigint | N |  | Y |  |  |  |
| RANDOM_ID | INT | Y |  | Y |  |  |  |
| MEMBER_ID | bigint | N |  | Y |  |  |  |
| LIKES_ID | bigint | N |  | Y |  |  |  |
| REPLY_ID | bigint | N |  | Y |  |  |  |

## RANDOM_Q

| 컬럼명 | 타입 및 길이 | Not null | PK | FK | UNIQUE | 기본값 | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RANDOM_ID | bigint | Y | Y |  |  |  |  |
| RANDOM_CONTENT | text | Y |  |  |  |  |  |

## MAP

| 컬럼명 | 타입 및 길이 | Not null | PK | FK | UNIQUE | 기본값 | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MAP_ID | bigint | Y | Y |  |  |  |  |
|  | varchar(255) | Y |  |  |  |  |  |
|  | text | Y |  |  |  |  |  |
|  | varchar(255) | Y |  | Y |  |  |  |
|  | int | Y |  |  |  | 0 |  |
|  | date | Y |  |  |  |  |  |

## TAG

| 컬럼명 | 타입 및 길이 | Not null | PK | FK | UNIQUE | 기본값 | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TAG_ID | bigint | Y | Y |  |  |  |  |
| TAG_NAME | varchar(255) | Y |  |  |  |  |  |
| DIARY_TAG_ID | bigint | Y |  | Y |  |  |  |

## Likes

| 컬럼명 | 타입 및 길이 | Not null | PK | FK | UNIQUE | 기본값 | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LIKES_ID | bigint | Y | Y |  |  |  |  |
| MEMBER_ID | bigint | Y |  | Y |  |  |  |

## CHECKLIST

| 컬럼명 | 타입 및 길이 | Not null | PK | FK | UNIQUE | 기본값 | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CHECK_ID | bigint | Y | Y |  |  |  |  |
| C_CONTENT | varchar(100) | Y |  |  |  |  |  |
| IS_CHECK | varchar(10) |  |  |  |  | N |  |
| MEMBER_ID | bigint | Y |  | Y |  |  |  |

## BUCKETLIST

| 컬럼명 | 타입 및 길이 | Not null | PK | FK | UNIQUE | 기본값 | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BUCKET_IT | bigint | Y | Y |  |  |  |  |
| B_CONTENT | varchar(100) | Y |  |  |  |  |  |
| IS_BUCKET | varchar() | N |  |  |  |  |  |
| MEMBER_ID | bigint | Y |  | Y |  |  |  |

## REPLY

| 컬럼명 | 타입 및 길이 | Not null | PK | FK | UNIQUE | 기본값 | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| REPLY_ID | bigint | Y | Y |  |  |  |  |
| REPLY_CONTENT | text | Y |  |  |  |  |  |
| MEMBER_ID | int | Y |  | Y |  |  |  |