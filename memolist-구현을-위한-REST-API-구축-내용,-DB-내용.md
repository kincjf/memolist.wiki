* RESTful API 구축
>- findAll : 모든 list를 가져옴(GET pastelbook.com/memolist/rest/memo)
>- findByTitle : {title}로 검색함(GET pastelbook.com/memolist/rest/memo/search/{title})
>- findById : {_id}로 검색함(GET pastelbook.com/memolist/rest/memo/{_id})
>- create : 데이터 생성(POST pastelbook.com/memolist/rest/memo)
>- update : {_id}에 해당하는 데이터 수정(PUT pastelbook.com/memolist/rest/memo/{_id})
>- remove : 데이터 삭제(DELETE pastelbook.com/memolist/rest/memo/{_id})


* DB 구축 내용
>- Table명 : MEMO_LIST
>- COLUMN : _id(int, primary key | auto increment), time(int, not null | unsigned), title(varchar(20), not null), memo_text(text, default null), memo_pic(text, default null)
>- _id - 순서정렬을 위한 값
>- time - 작성시간(int로 저장후 timestamp로 변환권장)
>-title - 글 제목
>- memo_text - 글 내용(Text)
>- memo_pic - 그림으로 그려진 내용을 base64로 뽑은 텍스트, <img>태그를 이용하여 데이터를 바로 변환 가능


* create, update에 대한 return parameter name : (_id, time, title, memoText, memoPicRawData)
> `[ ex > {"_id":6,"time":2000,"title":"initial4","memoText":null,"memoPicRawData":null} ,
   자세한건 pb.rest.jaxrs.vo.MemoData.java 확인]`
* create(POST), update(PUT) 실행시 request header에 (Content-Type : application/json)을 집어넣어 보낸다.
* 테스트는 REST Client를 받아서 하면 좋음(Webstorm이나 eclipse plugin으로 있음)
