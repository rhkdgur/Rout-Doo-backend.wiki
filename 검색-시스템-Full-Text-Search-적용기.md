# 검색 방법에 대한 고충

Spring JPA 와 Mysql을 이용한 어플리케이션에서는 검색을 이용할 때는 보통 `like`를 이용하여 데이터를 검색합니다.

아래는 Like를 이용한 예제 코드입니다.


> 예시 코드

* 장소에 대한 검색을 제목이나 내용으로 특정 문자를 가진 데이터를 조회하고자 할 경우입니다.
<pre>
<code>
## like를 이용한 검색
select * from place where title like '%{sstring}%' or content like '%{sstring}%'
</code>
</pre>
<br/>
* 각각의 title(제목) 과 content(내용) 컬럼에 `like`를 걸어서 조회하게 됩니다.

통합적인 title과 content를 위주로 검색을 하고자 할 경우도 있지만 반대로 검색 조건을 디테일하게 요구할 때도 있습니다.

아래는 디테일한 검색을 요구할 때 사용되는 간단한 코드입니다.

> 예시 코드

* 구체적으로 제목에 대한 타입을 지정하고 검색을 하는 경우

> if 조건을 이용하여 디테일한 검색을 유도합니다.
<pre>
<code>
## 자바 쿼리 조건 코드 (JPA 기준)
if(StringUtils.isBlank(searchDto.getSstring())) {
  if(searchDto.getStype().equals("title")){
     sql.and(qPlace.title.like("%"+searchDto.getSstring()+"%"));
  }
  if(searchDto.getStype().equals("content")){
     sql.and(qPlace.content.like("%"+searchDto.getSstring()+"%"));
  }
}

## Mysql 쿼리 구문
select * from place where title like '%{sstring}%' ## 제목을 기준으로 검색할 경우
select * from place where content like '%{sstring}%' ## 내용을 기준을 검색할 경우
</code>
</pre>
<br/>
위와 같이 sstring이라는 검색어라고 할 때 stype이라는 검색 기준을 디테일하게 검색 대상을 설정하여 진행할 수 있습니다.

## 그런데? 디테일하게 조회할 수 있고 컬럼들을 여러 조합하여 like로 조회하면 되는데 무엇 때문에 고충일까??

1. **like** 검색 기능은 데이터의 양이 많지 않을 경우에는 괜찮겠지만, 10만, 100만 건 이상이 넘어가는 시점에서 검색 용으로는 한계가 있습니다.
   - 그렇다고 like가 안좋다는 것은 아닙니다. 데이터의 양이 적거나 데이터 I/O가 많이 발생하지 않는 곳에서의 사용은 오히려 좋다고 봅니다.
2. **like**는 index scan이 되지 않는다는 단점이 있습니다. 그래서 데이터를 조회할 때 full scan이 발생합니다. 데이터가 많아질수록 성능 저하가 발생합니다.
   - 예시) select * from place where like '%{sstring}%' 넓은 범위를 기준으로 검색을 하게 되고, index가 불투명하게 됩니다.

## Full Text Search 등장

### Full Text Index
* MySQL에서 제공하는 시스템으로 InnoDB와 MyISAM에서만 지원하는 기술입니다.
* `like` 와 다르게 검색 대상을 index로 지정할 수 있으며, 지정된 컬럼 기준으로 검색을 진행합니다.
* `char`, `varchar`, `text` 타입 문자에서만 인덱싱이 가능합니다.

### Full Text Index 선언 방법

1. 테이블 생성 시
<pre>
<code>
CREATE TABLE 테이블명(
  ...
  FULLTEXT 인덱스이름 (열이름)
)
</code>
</pre>
<br/>

2.인덱스 생성 시
<pre>
<code>
CREATE FULLTEXT INDEX 인덱스 이름 ON 테이블 이름 (열 이름);

ALTER TABLE 테이블 이름 ADD FULLTEXT (열 이름);
</code>
</pre>

### Full Text Index 확인
<pre>
<code>
SHOW INDEX FROM 테이블 이름
</code>
</pre>

> 실제 적용 예시
* daily_routine_time_line(스케줄 타임라인) 테이블에 `title`과 `context`에 대한 full text index 설정

![image](https://github.com/rhkdgur/Rout-Doo-backend/assets/67618667/75794b68-938c-4e02-aa06-dbbe823b0fea)


[결과]

![image](https://github.com/rhkdgur/Rout-Doo-backend/assets/67618667/48a4a656-4d24-421f-be68-bbb100ffa77c)

`title` 과 `context` 컬럼에 FullText로 묶였다는 것을 알 수 있습니다.


### Full Text Search 해보기
<pre>
<code>
select * from 테이블 이름 MATCH(컬럼,컬럼...) AGAINST (텍스트 in boolean MODE);
# ex)
SELECT * FROM place WHERE MATCH (title,addr) AGAINST ("도봉구" in boolean MODE);
</code>
</pre>
<br/>

* MATCH ,, AGAINST 를 이용하여 조회를 할 수 있습니다.

[결과]

![image](https://github.com/rhkdgur/Rout-Doo-backend/assets/67618667/78136551-4494-46b6-87e6-bae5c5d6c552)



# Spring Boot JPA Full Text Search 설정하기

Full Text Search를 하기 위해서는 사용자 정의 함수를 설정해야 합니다.

> FunctionContributor 이용하여 사용자 함수를 정의 합니다.
<pre>
<code>
public class CustomFunctionContributor implements FunctionContributor {

    @Override
    public void contributeFunctions(FunctionContributions functionContributions) {

        functionContributions.getFunctionRegistry()
                .registerPattern("match_against_boolean","match (?1) against (?2 in boolean mode)",
                        functionContributions.getTypeConfiguration().getBasicTypeRegistry().resolve(DOUBLE));

        functionContributions.getFunctionRegistry()
                .registerPattern("match_daily_routine_community","match (?1,?2) against (?3 in boolean mode)",
                        functionContributions.getTypeConfiguration().getBasicTypeRegistry().resolve(DOUBLE));

        functionContributions.getFunctionRegistry()
                .registerPattern("match_place_insert_search","match (?1,?2) against (?3 in boolean mode)",
                        functionContributions.getTypeConfiguration().getBasicTypeRegistry().resolve(DOUBLE));

    }
}
</code>
</pre>
<br/>

> QueryDsL에 적용하기

* placeFullSearch라는 Full Text Search 메소드를 생성합니다.
<pre>
<code>
public BooleanExpression placeFullSearch(StringPath target, StringPath target2, String sstring) {
	if(!StringUtils.isBlank(sstring)){
		final String formattedSearchWord = "\"" + sstring + "\"";
		return Expressions.numberTemplate(Double.class, "function('match_place_insert_search', {0},{1},{2})",
		target, target2, formattedSearchWord).gt(0);
	}
	return null;
}
</code>
</pre>
<br/>

* QueryDSL 문의 where 조건에 추가합니다.
<pre>
<code>
List<PlaceSummaryResponse> places = jpaQueryFactory.select(
			Projections.constructor(
				PlaceSummaryResponse.class,
				qPlace.placeNum,
				qPlace.title,
				qPlace.categCd,
				qPublicCode.title,
				qPlace.addr,
				qPlace.addrDetail,
				qPlace.mapx,
				qPlace.mapy,
				qPlace.pstatus.stringValue(),
				qPlace.createDate,
				qPlace.modifyDate
			)
			).from(qPlace)
			.leftJoin(qPlaceComment).on(qPlace.placeNum.eq(qPlaceComment.place.placeNum))
			.leftJoin(qPlaceLike).on(qPlace.placeNum.eq(qPlaceLike.place.placeNum))
			.leftJoin(qPublicCode).on(qPublicCode.pubCd.eq(qPlace.categCd))
			.where(searchDto.getSstring().length() > 2 ? placeFullSearch(qPlace.title,qPlace.addr,searchDto.getSstring()) : 
                         commonQuery(searchDto))
			.offset(searchDto.getPageable().getOffset())
			.limit(searchDto.getPageable().getPageSize())
			.fetch();
</code>
</pre>