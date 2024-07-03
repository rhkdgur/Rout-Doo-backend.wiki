# 검색 방법에 대한 고충

Mysql를 이용하는 어플리케이션은 검색 방식에 있어서 보통 `like`를 이용하여 데이터를 검색합니다.

> 예시 코드

* 장소에 대한 검색을 제목이나 내용으로 찾고자 할 경우
<pre>
<code>
## like를 이용한 검색
select * from place where title like '%{sstring}%' or content like '%{sstring}%'
</code>
</pre>
<br/>

위와 같이 각각의 title(제목) 과 content(내용) 컬럼에 like를 걸어서 조회하게 됩니다.

아니면 통합 검색 개념이 아닌 stype으로 분리하여 세세한 검색을 유도하기도 합니다.

> 예시 코드

* 구체적으로 제목에 대한 타입을 지정하고 검색을 하는 경우

> java code 조건(간단하게 나타냈습니다.)
<pre>
<code>
if(StringUtils.isBlank(searchDto.getSstring())) {
  if(searchDto.getStype().equals("title")){
     sql.and(qPlace.title.like("%"+searchDto.getSstring()+"%"));
  }
  if(searchDto.getStype().equals("content")){
     sql.and(qPlace.content.like("%"+searchDto.getSstring()+"%"));
  }
}
</code>
</pre>
