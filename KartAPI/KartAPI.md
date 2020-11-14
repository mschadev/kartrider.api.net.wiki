KartAPI는 1개의 생성자, 6개의 정적 혹은 인스턴스 메서드로 이루어져 있습니다.  
HTTP 통신을 위한 클래스로 [System.Net.Http.HttpClient](https://docs.microsoft.com/ko-kr/dotnet/api/system.net.http.httpclient?view=netcore-3.1)를 사용합니다.  
KartAPI는 싱글톤 패턴으로 구현해 사용하는 것을 강력히 추천합니다.  
+ [싱글톤 디자인 패턴에 대해](싱글톤-디자인-패턴에-대해)
+ [예외 처리](KartAPI-예외-처리)
## 메서드
|이름|설명|정적 유무|
|---|---|---|
|[KartAPI](KartAPI-ctor)|생성자|N|
|[DownloadMetadata](KartAPI-DownloadMetadata)|메타데이터 압축 파일을 다운로드한다.|Y|
|[GetUserInfoByAccessId](KartAPI-GetUserInfoByAccessId)|유저 고유 식별자로 유저의 정보를 조회한다.|N|
|[GetUserInfoByNickname](KartAPI-GetUserInfoByNickname)|라이더명으로 유저의 정보를 조회한다.|N|
|[GetMatchesByAccessId](KartAPI-GetMatchesByAccessId)|유저 고유 식별자로 유저의 매치 리스트를 매치 타입별, startDate 기준 내림차순으로 반환한다.|N|
|[GetAllMatches](KartAPI-GetAllMatches)|모든 유저의 매치 리스트를 매치 타입별, start_date 기준 내림차순으로 반환한다.|N|
|[GetMatchDetail](KartAPI-GetMatchDetail)|매치 고유 식별자로 특정 매치의 상세 정보를 조회한다.|N|