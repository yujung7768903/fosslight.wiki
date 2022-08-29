OSS bulk registraion, Status upgrade 수행 중 발견한 문제
진행 이슈: https://fosslight.notion.site/OSS-bulk-registraion-Status-upgrade-AS-IS-TO-BE-backend-f5d6c7b4400a40e990bfb34d66d14200

# 작업 환경
>Notebook: MacBook Air m1.    
OS: macOS Big Sur 11.2    
Java: openjdk 11.0.14 2022-01-18 LTS    
MySQL: mysql Ver 8.0.29 for macos11.6 on arm64 (Homebrew)    
Docker: Docker version 20.10.11, build dea9396    

# 문제 발생 상황
* oss의 version이 null로 저장되어 있는 상태에서, 동일하게 version에 빈 값을 주고 데이터 등록을 시도할 때, 아래와 같은 에러가 발생함
```
ERROR 22-08-29 18:12:48[http-nio-8180-exec-4] [o.f.service.impl.OssServiceImpl:2687] - OSS Failed.
java.lang.NullPointerException: Cannot invoke "oss.fosslight.domain.OssMaster.setTotLicenseTxt(String)" because "ossMaster" is null
...
```
* 에러가 발생하지만, 데이터는 삽입됨.
## 예시
* OSS_MASTER의 OSS_ID, OSS_NAME, OSS_VERSION이 아래와 같이 저장되어 있는 상태에서    
    <img width="544" alt="Screen Shot 2022-08-29 at 6 17 05 PM" src="https://user-images.githubusercontent.com/68562176/187167963-9c15f656-948a-42fa-9475-59e65746b64c.png">

* 아래와 같은 데이터를 넣으려고 시도하면, 에러가 발샘함
![image](https://user-images.githubusercontent.com/68562176/187168477-67204a49-5dff-443f-a07c-bbeabad89d95.png)

* 하지만, 데이터는 삽입돼서 중복된 데이터가 생감    
    <img width="543" alt="Screen Shot 2022-08-29 at 6 20 46 PM" src="https://user-images.githubusercontent.com/68562176/187168699-20aa7925-63ec-4303-adbc-6c98f5c716df.png">


<details>
<summary>사용한 코드</summary>
<div markdown="1">
* OssController > saveAjaxJson
등록하려는 Oss의 NickName이 다른 Oss의 Name일 경우를 검사하도록 조건 추가

```java
	@PostMapping(value = OSS.BULK_REG_AJAX)
	public @ResponseBody
	ResponseEntity<Object> saveAjaxJson(
			@RequestBody List<OssMaster> ossMasters
			, HttpServletRequest req
			, HttpServletResponse res
			, Model model) {
		List<Map<String, String>> ossDataMapList = new ArrayList<>();
		Map<String, Object> resMap = new HashMap<>();

		if (ossMasters.isEmpty()) {
			//When the ossMaster List delivered from the client is empty (if the upload button is pressed without uploading the file)
			resMap.put("res", false);
			return makeJsonResponseHeader(resMap);
		}

		List<OssMaster> notSavedOss = new ArrayList<>();
		boolean licenseCheck;
		for (OssMaster oss : ossMasters) {
			log.info("================ oss name: " + oss.getOssName() + " ================");
			log.info("oss: " + oss);
			Map<String, String> ossDataMap = new HashMap<>();
			oss.setOssCopyFlag(CoConstDef.FLAG_NO);
			oss.setRenameFlag(CoConstDef.FLAG_NO);
			oss.setAddNicknameYn(CoConstDef.FLAG_YES); // Append nickname only
			licenseCheck = false;
			LicenseMaster licenseMaster;
			List<String> declaredLicenses = oss.getDeclaredLicenses();
			String downloadLocation = oss.getDownloadLocation();
			if (downloadLocation != null)
				oss.setDownloadLocations(downloadLocation.split(","));
			boolean[] check = new boolean[declaredLicenses.size() + 1];
			List<OssLicense> ossLicenses = new ArrayList<>();
			int licenseCount = 1;
			if (declaredLicenses == null) {
				log.warn("DeclaredLicenses is null:" + oss.getOssName());
				ossDataMap.put("gridId", oss.getGridId());
				ossDataMap.put("status", "X (Required missing)");
				ossDataMapList.add(ossDataMap);
				continue;
			}

			for (String licenseName : declaredLicenses) {
				licenseMaster = new LicenseMaster();
				licenseMaster.setLicenseName(licenseName);
				LicenseMaster existsLicense = licenseService.checkExistsLicense(licenseMaster);
				if (existsLicense == null) {
					log.info("Unconfirmed license:" + licenseName);
					licenseCheck = true;
					break;
				}
				check[licenseCount - 1] = true;
				OssLicense convert = new OssLicense();
				convert.setLicenseId(existsLicense.getLicenseId());
				convert.setLicenseName(existsLicense.getLicenseName());
				if (licenseCount > 1) convert.setOssLicenseComb("AND");
				else convert.setOssLicenseComb("");
				convert.setLicenseNameEx(existsLicense.getLicenseNameTemp());
				convert.setLicenseType(existsLicense.getLicenseType());
				if (CoConstDef.FLAG_YES.equals(existsLicense.getObligationNeedsCheckYn())) {
					convert.setObligation(CoConstDef.CD_DTL_OBLIGATION_NEEDSCHECK);
				} else if (CoConstDef.FLAG_YES.equals(existsLicense.getObligationDisclosingSrcYn())) {
					convert.setObligation(CoConstDef.CD_DTL_OBLIGATION_DISCLOSURE);
				} else if (CoConstDef.FLAG_YES.equals(existsLicense.getObligationNotificationYn())) {
					convert.setObligation(CoConstDef.CD_DTL_OBLIGATION_NOTICE);
				} else {
					convert.setObligation("");
				}
				convert.setObligationChecks(existsLicense.getObligationChecks());
				ossLicenses.add(convert);
				licenseCount++;
			}
			for (String licenseName : oss.getDetectedLicenses()) {
				licenseMaster = new LicenseMaster();
				licenseMaster.setLicenseName(licenseName);
				LicenseMaster existsLicense = licenseService.checkExistsLicense(licenseMaster);
				if (existsLicense == null) {
					log.info("Unconfirmed license:" + licenseName);
					licenseCheck = true;
					break;
				}
			}
			if (licenseCheck) {
				log.warn("Add failed due to declared license:" + oss.getOssName());
				ossDataMap.put("gridId", oss.getGridId());
				ossDataMap.put("status", "X (Unconfirmed license)");
				ossDataMapList.add(ossDataMap);
				continue;
			}

			for (int i = 0; i < ossLicenses.size(); i++) {
				OssLicense ossLicense = ossLicenses.get(i);
				if (!check[i]) continue;
				if (licenseCount <= 2) ossLicense.setLicenseType("S");
				else ossLicense.setLicenseType("M");
			}
			oss.setOssLicenses(ossLicenses);

			if (licenseCount > 2) oss.setLicenseDiv("M");
			else oss.setLicenseDiv("S");

			boolean checkDuplicated = true;
			if (ossService.checkExistsOss(oss) != null) {
				log.warn("Same OSS, version already exists.:" + oss.getOssName() + " v" + oss.getOssVersion());
				ossDataMap.put("gridId", oss.getGridId());
				ossDataMap.put("status", "X (Duplicated Version)");
				ossDataMapList.add(ossDataMap);
				checkDuplicated = false;
			} else {
				OssMaster nameCheck = new OssMaster();
				nameCheck.setOssName(oss.getOssName());
				nameCheck.setOssNameTemp(oss.getOssName());
				OssMaster checkName = ossService.checkExistsOssNickname2(nameCheck);
				if (checkName != null) {
					log.warn(oss.getOssName() + " is stored as a name in " + checkName.getOssName());
					ossDataMap.put("gridId", oss.getGridId());
					ossDataMap.put("status", "X (Duplicated : " + oss.getOssName() + ")");
					ossDataMapList.add(ossDataMap);
					checkDuplicated = false;
				}
			}

			if (checkDuplicated && oss.getOssNicknames() != null) {
				log.info("oss name: " + oss.getOssName());
				log.info("nick list: " + oss.getOssNicknames());
				for (String nick : oss.getOssNicknames()) {
					log.info("nick: " +  nick);
					OssMaster nickCheck = new OssMaster();
					nickCheck.setOssName(nick);
					nickCheck.setOssNameTemp(oss.getOssName());
					OssMaster checkNick = ossService.checkExistsOssNickname(nickCheck);
					if (checkNick != null) {
						log.warn(nick + " is stored as a nick in " + checkNick.getOssName());
						ossDataMap.put("gridId", oss.getGridId());
						ossDataMap.put("status", "X (Duplicated : " + nick + ")");
						ossDataMapList.add(ossDataMap);
						checkDuplicated = false;
						break;
					}
				}
			}
			if (checkDuplicated) {
				Map<String, Object> result = ossService.saveOss(oss);
				if (result.get("resCd").equals("10")) {
					ossDataMap.put("gridId", oss.getGridId());
					ossDataMap.put("status", "O");
					ossDataMapList.add(ossDataMap);
				}
			}
		}
		resMap.put("res", true);
		resMap.put("value", ossDataMapList);
		log.info(resMap.toString());
		return makeJsonResponseHeader(resMap);
	}
```

</div>
</details>

<details>
<summary>에러 로그</summary>
<div markdown="1">

```
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1006] - ================ oss name: sample2 ================
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1007] - oss: ComBean [curPage=1, pageListSize=10, blockSize=10, totListSize=0, totBlockSize=0, startIndex=0, schCondition=null, schValue=null, sortField=, sortOrder=, schQueryString=null, hotYn=N]
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.f.service.impl.OssServiceImpl:2498] - ================ OssServiceImpl - saveOss ===================
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.f.service.impl.OssServiceImpl:2500] - ossMaster: ComBean [curPage=1, pageListSize=10, blockSize=10, totListSize=0, totBlockSize=0, startIndex=0, schCondition=null, schValue=null, sortField=, sortOrder=, schQueryString=null, hotYn=N]
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.f.service.impl.OssServiceImpl:2611] - ossMaster: ComBean [curPage=1, pageListSize=10, blockSize=10, totListSize=0, totBlockSize=0, startIndex=0, schCondition=null, schValue=null, sortField=, sortOrder=, schQueryString=null, hotYn=N]
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.f.service.impl.OssServiceImpl:464] - ossMaster: ComBean [curPage=1, pageListSize=10, blockSize=10, totListSize=0, totBlockSize=0, startIndex=0, schCondition=null, schValue=null, sortField=, sortOrder=, schQueryString=null, hotYn=N]
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.f.service.impl.OssServiceImpl:235] - ossMaster: ComBean [curPage=1, pageListSize=10, blockSize=10, totListSize=0, totBlockSize=0, startIndex=0, schCondition=null, schValue=null, sortField=, sortOrder=, schQueryString=null, hotYn=N]
ERROR 22-08-29 17:59:08[http-nio-8180-exec-10] [o.f.service.impl.OssServiceImpl:2687] - OSS Failed.
java.lang.NullPointerException: Cannot invoke "oss.fosslight.domain.OssMaster.setTotLicenseTxt(String)" because "ossMaster" is null
	at oss.fosslight.service.impl.OssServiceImpl.getOssMasterOne(OssServiceImpl.java:244)
	at oss.fosslight.service.impl.OssServiceImpl.work(OssServiceImpl.java:465)
	at oss.fosslight.service.impl.OssServiceImpl.saveOss(OssServiceImpl.java:2612)
	at oss.fosslight.service.impl.OssServiceImpl$$FastClassBySpringCGLIB$$d92b109b.invoke(<generated>)
	at org.springframework.cglib.proxy.MethodProxy.invoke(MethodProxy.java:218)
	at org.springframework.aop.framework.CglibAopProxy.invokeMethod(CglibAopProxy.java:386)
	at org.springframework.aop.framework.CglibAopProxy.access$000(CglibAopProxy.java:85)
	at org.springframework.aop.framework.CglibAopProxy$DynamicAdvisedInterceptor.intercept(CglibAopProxy.java:704)
	at oss.fosslight.service.impl.OssServiceImpl$$EnhancerBySpringCGLIB$$bec1db56.saveOss(<generated>)
	at oss.fosslight.controller.OssController.saveAjaxJson(OssController.java:1129)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:64)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.springframework.web.method.support.InvocableHandlerMethod.doInvoke(InvocableHandlerMethod.java:205)
	at org.springframework.web.method.support.InvocableHandlerMethod.invokeForRequest(InvocableHandlerMethod.java:150)
	at org.springframework.web.servlet.mvc.method.annotation.ServletInvocableHandlerMethod.invokeAndHandle(ServletInvocableHandlerMethod.java:117)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.invokeHandlerMethod(RequestMappingHandlerAdapter.java:895)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.handleInternal(RequestMappingHandlerAdapter.java:808)
	at org.springframework.web.servlet.mvc.method.AbstractHandlerMethodAdapter.handle(AbstractHandlerMethodAdapter.java:87)
	at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:1067)
	at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:963)
	at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:1006)
	at org.springframework.web.servlet.FrameworkServlet.doPost(FrameworkServlet.java:909)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:681)
	at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:883)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:764)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:227)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:53)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:327)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.invoke(FilterSecurityInterceptor.java:115)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.doFilter(FilterSecurityInterceptor.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:122)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:116)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:126)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AnonymousAuthenticationFilter.doFilter(AnonymousAuthenticationFilter.java:109)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.servletapi.SecurityContextHolderAwareRequestFilter.doFilter(SecurityContextHolderAwareRequestFilter.java:149)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.savedrequest.RequestCacheAwareFilter.doFilter(RequestCacheAwareFilter.java:63)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:219)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:213)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:103)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:89)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.header.HeaderWriterFilter.doHeadersAfter(HeaderWriterFilter.java:90)
	at org.springframework.security.web.header.HeaderWriterFilter.doFilterInternal(HeaderWriterFilter.java:75)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:110)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:80)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.request.async.WebAsyncManagerIntegrationFilter.doFilterInternal(WebAsyncManagerIntegrationFilter.java:55)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.FilterChainProxy.doFilterInternal(FilterChainProxy.java:211)
	at org.springframework.security.web.FilterChainProxy.doFilter(FilterChainProxy.java:183)
	at org.springframework.web.filter.DelegatingFilterProxy.invokeDelegate(DelegatingFilterProxy.java:354)
	at org.springframework.web.filter.DelegatingFilterProxy.doFilter(DelegatingFilterProxy.java:267)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.web.filter.CharacterEncodingFilter.doFilterInternal(CharacterEncodingFilter.java:201)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at oss.fosslight.common.CorsFilter.doFilter(CorsFilter.java:40)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:197)
	at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:97)
	at org.apache.catalina.authenticator.AuthenticatorBase.invoke(AuthenticatorBase.java:541)
	at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:135)
	at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:92)
	at org.apache.catalina.core.StandardEngineValve.invoke(StandardEngineValve.java:78)
	at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:360)
	at org.apache.coyote.http11.Http11Processor.service(Http11Processor.java:399)
	at org.apache.coyote.AbstractProcessorLight.process(AbstractProcessorLight.java:65)
	at org.apache.coyote.AbstractProtocol$ConnectionHandler.process(AbstractProtocol.java:890)
	at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.doRun(NioEndpoint.java:1743)
	at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:49)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1191)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:659)
	at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:61)
	at java.base/java.lang.Thread.run(Thread.java:832)
ERROR 22-08-29 17:59:08[http-nio-8180-exec-10] [o.f.service.impl.OssServiceImpl:2688] - Cannot invoke "oss.fosslight.domain.OssMaster.setTotLicenseTxt(String)" because "ossMaster" is null
java.lang.NullPointerException: Cannot invoke "oss.fosslight.domain.OssMaster.setTotLicenseTxt(String)" because "ossMaster" is null
	at oss.fosslight.service.impl.OssServiceImpl.getOssMasterOne(OssServiceImpl.java:244)
	at oss.fosslight.service.impl.OssServiceImpl.work(OssServiceImpl.java:465)
	at oss.fosslight.service.impl.OssServiceImpl.saveOss(OssServiceImpl.java:2612)
	at oss.fosslight.service.impl.OssServiceImpl$$FastClassBySpringCGLIB$$d92b109b.invoke(<generated>)
	at org.springframework.cglib.proxy.MethodProxy.invoke(MethodProxy.java:218)
	at org.springframework.aop.framework.CglibAopProxy.invokeMethod(CglibAopProxy.java:386)
	at org.springframework.aop.framework.CglibAopProxy.access$000(CglibAopProxy.java:85)
	at org.springframework.aop.framework.CglibAopProxy$DynamicAdvisedInterceptor.intercept(CglibAopProxy.java:704)
	at oss.fosslight.service.impl.OssServiceImpl$$EnhancerBySpringCGLIB$$bec1db56.saveOss(<generated>)
	at oss.fosslight.controller.OssController.saveAjaxJson(OssController.java:1129)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:64)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.springframework.web.method.support.InvocableHandlerMethod.doInvoke(InvocableHandlerMethod.java:205)
	at org.springframework.web.method.support.InvocableHandlerMethod.invokeForRequest(InvocableHandlerMethod.java:150)
	at org.springframework.web.servlet.mvc.method.annotation.ServletInvocableHandlerMethod.invokeAndHandle(ServletInvocableHandlerMethod.java:117)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.invokeHandlerMethod(RequestMappingHandlerAdapter.java:895)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.handleInternal(RequestMappingHandlerAdapter.java:808)
	at org.springframework.web.servlet.mvc.method.AbstractHandlerMethodAdapter.handle(AbstractHandlerMethodAdapter.java:87)
	at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:1067)
	at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:963)
	at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:1006)
	at org.springframework.web.servlet.FrameworkServlet.doPost(FrameworkServlet.java:909)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:681)
	at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:883)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:764)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:227)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:53)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:327)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.invoke(FilterSecurityInterceptor.java:115)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.doFilter(FilterSecurityInterceptor.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:122)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:116)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:126)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AnonymousAuthenticationFilter.doFilter(AnonymousAuthenticationFilter.java:109)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.servletapi.SecurityContextHolderAwareRequestFilter.doFilter(SecurityContextHolderAwareRequestFilter.java:149)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.savedrequest.RequestCacheAwareFilter.doFilter(RequestCacheAwareFilter.java:63)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:219)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:213)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:103)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:89)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.header.HeaderWriterFilter.doHeadersAfter(HeaderWriterFilter.java:90)
	at org.springframework.security.web.header.HeaderWriterFilter.doFilterInternal(HeaderWriterFilter.java:75)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:110)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:80)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.request.async.WebAsyncManagerIntegrationFilter.doFilterInternal(WebAsyncManagerIntegrationFilter.java:55)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.FilterChainProxy.doFilterInternal(FilterChainProxy.java:211)
	at org.springframework.security.web.FilterChainProxy.doFilter(FilterChainProxy.java:183)
	at org.springframework.web.filter.DelegatingFilterProxy.invokeDelegate(DelegatingFilterProxy.java:354)
	at org.springframework.web.filter.DelegatingFilterProxy.doFilter(DelegatingFilterProxy.java:267)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.web.filter.CharacterEncodingFilter.doFilterInternal(CharacterEncodingFilter.java:201)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at oss.fosslight.common.CorsFilter.doFilter(CorsFilter.java:40)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:197)
	at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:97)
	at org.apache.catalina.authenticator.AuthenticatorBase.invoke(AuthenticatorBase.java:541)
	at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:135)
	at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:92)
	at org.apache.catalina.core.StandardEngineValve.invoke(StandardEngineValve.java:78)
	at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:360)
	at org.apache.coyote.http11.Http11Processor.service(Http11Processor.java:399)
	at org.apache.coyote.AbstractProcessorLight.process(AbstractProcessorLight.java:65)
	at org.apache.coyote.AbstractProtocol$ConnectionHandler.process(AbstractProtocol.java:890)
	at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.doRun(NioEndpoint.java:1743)
	at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:49)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1191)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:659)
	at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:61)
	at java.base/java.lang.Thread.run(Thread.java:832)
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1006] - ================ oss name: hi ================
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1007] - oss: ComBean [curPage=1, pageListSize=10, blockSize=10, totListSize=0, totBlockSize=0, startIndex=0, schCondition=null, schValue=null, sortField=, sortOrder=, schQueryString=null, hotYn=N]
WARN  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1090] - Same OSS, version already exists.:hi v2
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1006] - ================ oss name: sample_nick ================
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1007] - oss: ComBean [curPage=1, pageListSize=10, blockSize=10, totListSize=0, totBlockSize=0, startIndex=0, schCondition=null, schValue=null, sortField=, sortOrder=, schQueryString=null, hotYn=N]
WARN  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1101] - sample_nick is stored as a name in hi
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1006] - ================ oss name: hihi ================
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1007] - oss: ComBean [curPage=1, pageListSize=10, blockSize=10, totListSize=0, totBlockSize=0, startIndex=0, schCondition=null, schValue=null, sortField=, sortOrder=, schQueryString=null, hotYn=N]
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1110] - oss name: hihi
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1111] - nick list: [Ljava.lang.String;@2b985850
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1113] - nick: hello
WARN  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1119] - hello is stored as a nick in hi
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1006] - ================ oss name: hihi ================
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1007] - oss: ComBean [curPage=1, pageListSize=10, blockSize=10, totListSize=0, totBlockSize=0, startIndex=0, schCondition=null, schValue=null, sortField=, sortOrder=, schQueryString=null, hotYn=N]
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1110] - oss name: hihi
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1111] - nick list: [Ljava.lang.String;@7ca5c835
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1113] - nick: sample
WARN  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1119] - sample is stored as a nick in sample
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1006] - ================ oss name: hihi ================
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1007] - oss: ComBean [curPage=1, pageListSize=10, blockSize=10, totListSize=0, totBlockSize=0, startIndex=0, schCondition=null, schValue=null, sortField=, sortOrder=, schQueryString=null, hotYn=N]
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1034] - Unconfirmed license:unconfirmed-license
WARN  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1070] - Add failed due to declared license:hihi
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1006] - ================ oss name: hi ================
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1007] - oss: ComBean [curPage=1, pageListSize=10, blockSize=10, totListSize=0, totBlockSize=0, startIndex=0, schCondition=null, schValue=null, sortField=, sortOrder=, schQueryString=null, hotYn=N]
WARN  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1090] - Same OSS, version already exists.:hi v2
INFO  22-08-29 17:59:08[http-nio-8180-exec-10] [o.fosslight.controller.OssController:1139] - {res=true, value=[{gridId=null, status=X (Duplicated Version)}, {gridId=null, status=X (Duplicated : sample_nick)}, {gridId=null, status=X (Duplicated : hello)}, {gridId=null, status=X (Duplicated : sample)}, {gridId=null, status=X (Unconfirmed license)}, {gridId=null, status=X (Duplicated Version)}]}
```

</div>
</details>