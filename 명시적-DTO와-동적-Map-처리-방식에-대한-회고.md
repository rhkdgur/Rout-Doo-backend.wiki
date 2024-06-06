## API 응답 결과 요청에 대한 처리를 어떻게 해야할까?에 대한 나의 회고

API 요청에 대한 응답결과를 처리하는 방법은 딱히 정해져 있다고 생각하지 않습니다.

하지만 `무엇이 더 괜찮은 방식이냐`라는 것을 따졌을때는 고민이 되는 부분이 있었습니다.

처음 JPA를 하면서 DTO에 대한 저의 생각은 Entity 와 DTO는 1대1이어야 한다 , 

무슨 말이냐면 Entity 하나에 너무 많은 DTO를 가지는 것은 불편하다라고 생각 했었습니다.
 
DTO가 많은 것은 오히려 가독성을 떨어뜨리는 요소라고 생각을 했기 때문입니다.

그래서 생각하고 한 방법은 ModelMap을 만들자 즉, `Map<String,Object> 를 전역으로 선언하여 모든 컨트롤러에서 사용할 수 있도록 하자` 였습니다.

예시)
<pre>
<code>
public class BaseController {
	
	protected final Logger logger = LoggerFactory.getLogger(this.getClass());
	
	/**결과 처리 Map*/
	protected Map<String,Object> modelMap = null;

	//modelMap 초기화
	@ModelAttribute
	protected void initModelMap(){
		modelMap = new LinkedHashMap<>();
	}
}

//사용방법

modelMap.put("resultList",resultList);
modelMap.put("vo", vo);

return modelMap;

</code>
</pre>

위와 같이 상속 컨트롤러 `BaseController`를 만들었고 ModelMap이라는 맵을 공통 결과처리 용으로 설정했었습니다.

여기서 발생했던 이슈가 있었는데 스프링은 DI 방식으로 프로그램 실행시 한번 선언되기 때문에 매번 modelMap이 새로 초기화가 되는 방식은 아니었습니다.

그렇다보니 여러 API가 요청될때 ModelMap에 기존 잔재의 데이터들이 남아있어 불일치적인 데이터가 노출되는 경우가 있었습니다.

이러한 이슈를 해결하기 위해 `@ModelAttribute`를 선언하여 지속적으로 초기화를 시켜주었습니다.

Controller에서는 해당 응답결과는 모두 Map에 담아서 전달했었습니다.

하지만 결국 다시 모두 DTO로 변경하게 되었습니다.

## 동적 Map response 에서 명시적 Dto response로 변경한 이유

동적 할당의 단점
* 동적 Map response 처리방식에는 오류를 잡는데 있어서 어려움이 있을 수 있다고 판단했습니다.
* 모두 ModelMap으로 처리하고 있기 때문에 프로그램의 크기나 API가 많아질 경우 버그가 발생했을때 확인하기가 어려움이 있을거라 판단했습니다.
* 그리고 오히려 Map을 이용하여 처리하게 되면 가독성에 있어서 더 떨어지는 효과를 가져왔다고 판단하였습니다.
* 길어지는 코드내에서 여러 결과값을 같이 전달해야할때 map에 담아 처리하는 과정에서 사람의 실수로 key값 명칭을 잘못전달할 수 있고 
  key값 명칭을 일관성있게 설정하지 못할 수 있다는 점에서 문제가 있다고 판단하였습니다.

명시적 할당의 이유
* 명시적 DTO를 사용하게 된다면 위와 같이 발생하는 이슈들을 컴파일 단계에서 발견할 수도 있으며, 특정 버그 위치를 파악하는데 가독성이 좋다고 판단했습니다.
* 동적 할당과 다르게 일관성 있는 데이터 전달이 가능하며, DTO가 많아지면 유지보수에 어려움이 있을 수 있다고 하지만 동적 DTO전달 보다는 훨씬 가독성이 뛰어나다는 것을 알 수 있었습니다.

## 회고 마무리하면서...
비록 모두 동적 Map처리로 진행하였다가 다시 처음부터 다시 리팩토링해야하는 일이 있었지만 프로젝트의 크기가 커지기 전에 리팩토링을 진행할 수 있어서 다행이라고 생각했습니다.

그리고 이렇한 고민들이 저에게 큰 밑거름이 되지 않았을까하는 생각이들어 좋았습니다.
