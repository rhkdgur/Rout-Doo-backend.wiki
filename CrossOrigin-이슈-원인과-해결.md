## CORS란
* HTTP헤더로서 한 출처에서 실행중인 웹을 다른 출처로 데이터나 리소스 접근권한을 부여하도록 브라우저에게 알려주는 매커니즘을 말한다.



## CORS 이슈가 발생하는 원인
1. HTTP와 HTTPS 관계
+ 서로 다른 헤더 권한일 경우 HTTP가 한 단계 더 높은 HTTPS에 접근하고자 할 때 접근이 불가능하여 에러가 발생하게 됩니다.
  + 이럴 경우 같은 권한을 가질 수 있도록 해줘야 합니다.
    + HTTPS로 올리는 방법 아니면 HTTPS인 도메인을 낮추는 방법을 통해 동일하게 해줘야 합니다.
  + 이 밖에 만약 백엔드 서버내에서 외부 HTTPS 요청을 할 경우 SSL 위반에 걸려 막히는 경우가 있습니다.
    + SSL 무시 즉 우회처리 방식을 통해 요청 할 수 있습니다. 허나 이 방법은 완벽한 대체 방법이 아닐 수 있습니다.



2. 서로 다른 출처의 도메인일 경우
+ CORS는 리소스 접근 권한을 부여하는 방법으로 같은 도메인 내에서는 접근을 허용해주고 있습니다.
  + 하지만 서로 다른 도메인 즉 외부 서버일 경우 서로 독립적인 관계를 가지기 때문에 보안적 이슈로 인해 접근이 불가능하게 됩니다.


* 발생 원인 이미지 
<img width="822" alt="image" src="https://github.com/rhkdgur/Rout-Doo-backend/assets/67618667/02ebdde7-5c33-42cb-9c40-be80877413cb">



## 나의 프로젝트에서의 CROS 이슈는 무엇인가?
+ 프론트 서버와 백엔드 서버를 분리하여 테스트를 하는 과정에서 서로 다른 도메인을 가지는 서버를 구축을 하게 되었었습니다.
  + 그렇게 되므로서 같은 서버를 공유하는 개념이 아닌 서로 독립적인 서버로 유지가 되면서 프론트엔드에서 요청시 보안적인 이슈가 발생하게 되었습니다.



## 해결 방안
Spring에서는 CorsFilter 클래스를 제공하고 있습니다. 필터를 통해서 특정 도메인에 대한 접근을 허용하게 된다면 , Cors 이슈를 해결할 수 있습니다.

### CorsFilter에 대한 코드
<pre>
<code>
@Configuration
public class CorsFilterConfig {

	@Bean
	CorsFilter corsFilter() {
		CorsConfiguration config = new CorsConfiguration();
		config.setAllowCredentials(true);
		config.setAllowedOriginPatterns(List.of("http://localhost:3000","http://localhost:8080","http://routidoo.store","https://routidoo.store","https://routidoo001.cafe24.com"));
		config.setAllowedMethods(List.of(HttpMethod.POST.name(),HttpMethod.GET.name(),HttpMethod.PUT.name(),HttpMethod.DELETE.name()));
		config.addAllowedHeader("*");
		config.setMaxAge(3000L); //캐싱 시간

		UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
		source.registerCorsConfiguration("/**", config);
		return new CorsFilter(source);
	}

}
</code>
</pre>

위의 코드 중 `CorsConfiguration` 클래스에서 제공하는 `setAllowedOriginPatterns` 메소드가 있습니다.

해당 메소드에 외부에서 접근하였을 때 해당 접근하는 도메인을 설정할 수 있어 설정된 도메인만 접근이 가능하도록 할 수 있습니다.

그리고 `setAllowedMethods`를 통해 RESTFul를 설정할 수 있습니다. 

이 설정을 하지 않을 경우 아무리 같은 도메인이라도 해당 HTTP method에 대한 허용이 없을 경우

CORS 에서 오류가 발생하게 됩니다.


### JWT 로그인 Token을 프론트에 전달하는 과정에서 발생한 CORS 이슈 (서로 다른 도메인을 사용하는 경우에 해당합니다. ^^)
<pre>
<code>
//세션 정보 등록
String token = memberSession.createMemberSession((MemberDto)result.getElement());
HttpHeaders httpHeaders = new HttpHeaders();
//api 요청하는 서버와 도메인이 다르기 떄문에 cross-origin 이슈가 발생하므로 허용 처리 
httpHeaders.add(HttpHeaders.ACCESS_CONTROL_EXPOSE_HEADERS, HttpHeaders.AUTHORIZATION);
httpHeaders.set(HttpHeaders.AUTHORIZATION, token);
return ResponseEntity.ok().headers(httpHeaders).body(CommonResponse.resOnlyMessageOf("로그인에 성공하였습니다."));
</code>
</pre>
* 위의 코드에서 보게 되면 token 결과 값을 `HttpHeaders`의 `AUTHORIZATION`에 token을 담아서 전달하는 것을 확인할 수 있습니다.
* 이 과정에서 해당 결과 값을 프론트엔드에서 받을려고 한다면 도메인이 다르기 떄문에 CORS 이슈로 `HttpHeader.AUTHORIZATION` 값은 undefined로 받게 됩니다.
* 이러한 이슈를 해결하기 위해서 `HttpHeaders`에 선언하고자 하는 `HttpHeaders.AUTHORIZATION` 설정 값에 대하여 다른 도메인에서의 확인을 허용해주어야 합니다.
* 그렇게 하기 위해 `HttpHeaders.ACCESS_CONTROL_EXPOSE_HEADERS`에 `HttpHeaders.AUTHORIZATION` 값을 세팅함으로써 해결 할 수 있게됩니다.