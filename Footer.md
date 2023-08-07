## 소개
페이지에 대한 간단한 소개와 팀에 대한 설명을 작성해 놓았습니다.<br>


## Footer
여러 페이지에 중복되어 쓰이는 부분을 JSP 액션 태그로 페이지의 특정 부분에 Footer의 내용을 삽입하여<br>
코드의 중복을 줄이고 성능을 향상시키며 관리/업데이트에 용이하게 만들었습니다.

![KakaoTalk_Snapshot_20230808_020026](https://github.com/ijaeu/sunnyProject/assets/126428545/c193cb76-ca5d-43e2-b5ff-171e3b188135)


사용하고 싶은 페이지에
```
<jsp:include page="${pageContext.request.contextPath}/app/admin/adminFooter.jsp" />
```
를 작성하여 삽입되게 만들었습니다. 