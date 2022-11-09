# API 명세서

### auth

|  | http-method | API Path | 설명 |
| --- | --- | --- | --- |
| 회원가입 | POST | /register | 회원 가입 |
| 로그인 | POST | /auth/login | 로그인 |
| 로그아웃 | GET | /logout | 로그아웃 |
|  | GET | /refresh | JWT 토큰 Refresh |
| 탈퇴 | DELETE | /member |  |

### register

- req
    - 상세 정보
      
        ```json
        {
        	"email" : "sss@aaa.com",
          "password" : "adfasdf",
          "nickname" : "babo"
        }
        ```
    
- res
    - 상세정보
        - state 200
          
            ```json
            {
            	
            }
            ```
            
        - state 400
          
            ```json
            {
            
            }
            ```
            
    

### member

|  | http-method | API Path | 설명 |
| --- | --- | --- | --- |
| 내 전체 정보 | GET | /member/me | 나의 회원정보 조회 |
| 내 일기 전체 | GET | /member/me/diaries | 내 모든 다이어리 |
| 내가 좋아요 한 글 조회 | GET | /member/me/likes | 내가 좋아요 누른 모든 글 조회 |
| 내 정보 수정 | PATCH | /member/{member-id} | 회원 정보 수정 |
| 타인의 정보 | GET | /member/{member-id} | 다른 사람의 마이페이지 조회 |
| 타인의 모든 일기 | GET | /member/{member-id}/diaries | 다른 사람의 일기 조회 |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

### diary (태그, 경비 포함)

|  | http-method | API Path | 설명 |
| --- | --- | --- | --- |
| 일기 작성 | POST | /diary |  |
| 일기 조회 | GET | /diary/{diary-id} |  |
| 일기 수정 | PATCH | /diary/{diary-id} |  |
| 일기 삭제 | DELETE | /diary/{diary-id} |  |

### map

|  | http-method | API Path | 설명 |
| --- | --- | --- | --- |
| 나의 지도 조회 | GET |  |  |
| 타인의 지도 조회 | GET |  | 타인의 마이페이지에서 지도 조회 |
| 지도 색상 추가 | POST |  |  |
| 지도 색상 변경 | PATCH |  |  |
| 지도 색상 삭제 | DELETE |  |  |

### tag

|  | http-method | API Path | 설명 |
| --- | --- | --- | --- |
| 태그 전체 조회 | GET | /tags | 해당 태그를 가진 모든 일기 가져오기 |

### like

|  | http-method | API Path | 설명 |
| --- | --- | --- | --- |
| 일기 1개
좋아요 조회 | GET | /likes/{dairy-id} | 좋아요 누른 모든 사람 |
| 좋아요 등록/취소 | POST | /like | 좋아요 등록 취소 |

**SEARCH**

|  | http-method | API Path | 설명 |
| --- | --- | --- | --- |
| 전체 일기 
태그 검색 | GET | /search?tag=name | 태그 달린 모든 일기 검색 |
| 나의 일기 
태그로 검색 | GET | /search/my-diary?tag=name | 태그 달린 모든 내 일기 검색  |

**CHECK**

|  | http-method | API Path | 설명 |
| --- | --- | --- | --- |
| 체크리스트 조회 | GET | /check-list |  |
| 체크리스트 작성 | POST | /check-list |  |
| 체크리스트 수정 | PATCH | /check-list/{check-id} |  |
| 체크리스트 삭제 | DELETE | /check-list/{check-id} |  |

**BUCKET**

|  | http-method | API Path | 설명 |
| --- | --- | --- | --- |
| 버킷리스트 조회 | GET | /bucket-list |  |
| 버킷리스트 작성 | POST | /bucket-list |  |
| 버킷리스트 수정 | PATCH | /bucket-list/{bucket-id} |  |
| 버킷리스트 삭제 | DELETE | /bucket-list/{bucket-id} |  |

**REPLY**

|  | http-method | API Path | 설명 |
| --- | --- | --- | --- |
| 댓글 전체 조회 | GET | /replies/{diary-id} |  |
| 댓글 생성 | POST | /reply/{reply-id} |  |
| 댓글 수정 | PATCH | /reply/{reply-id} |  |
| 댓글 삭제 | DELETE | /reply/{reply-id} |  |