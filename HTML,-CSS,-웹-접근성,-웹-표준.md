## HTML (Hyper Text Markup Language)  
웹 브라우저에서 동작하며 웹 페이지를 만들기 위한 언어로 꾸밈없는 문서라고 표현하고 싶다.  

Tag? 정보를 정의하는 형식

DTD? 문서 상단에 이 문서는 어떤 타입이다, 라도 정의하는데 개인적으로는 HTML5 이후로 고려하지 않고 있다.  

## CSS (Cascading Style Sheets)
html의 문서를 특정 tag, class, id 등을 선택자로 사용해서 꾸밀 수 있는 언어이다.  

### display:flex
과거에는 display:box, display:flexbox 와 같이 사용 되었지만 최근 명세에는 display:flex로 정의 되어 있다.  
* ie: display: flexbox / other: display: flex

## 웹 접근성
웹 접근성 체크 리스트: http://nuli.navercorp.com/sharing/a11y/checklist  

* WAI-ARIA
  * 요소에 역할, 상태, 속성을 부여해서 보조 기술일 뿐.
  * Accessible Rich Internet Applications
  * 장애를 가진 사람에게 웹 컨텐츠, 웹 어플리케이션이 조금 더 접근성을 갖도록 하는 방법들을 정의
  * WAI-ARIA는 특정 요소에 특정 역할(role)을 부여할 수 있는 규격이다.
`<span onclick="location.href='#'" role="link">LINK</span>`
  * 역할(role) 외에 상태(state)나 속성(Property)을 부여할 수 있다.
`<span role="checkbox" aria-checked="aria-checked">CHECKBOX</span>`  

## 다국어 폰트 대응
<PC> 
[영어/터키어/러시아어/스페인어/베트남]
1순위 : Arimo (Regular/Bold)
2순위 : Tahoma (Regular/Bold)
 
[한국어]
1순위 : 나눔고딕 (Regular/Bold)
2순위 : 맑은고딕 (Regular/Bold)
3순위 : 돋움
 
[일본어]
1순위 : Meiryo UI (Regular/Bold)
2순위 : Meiryo (Regular/Bold)
3순위 : Hiragino Kaku Gothic Pro (Regular/Bold)
4순위 : MS PGothic
 
[중국어 CN]
1순위 : MS JhengHei (Regular/Bold)
2순위 : MS PGothic
 
[중국어 TW]
1순위 : MS JhengHei (Regular/Bold)
2순위 : MS PGothic
 
[태국어]
1순위 : Tahoma (Regular/Bold)
2순위 : Arial Unicode MS