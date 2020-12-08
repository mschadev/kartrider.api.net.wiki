## MatchResponse GetMatchesByAccessId(string, DateTime?=null, DateTime?=null, int=0, int=10, string[]null)
유저가 진행한 매치 리스트를 조회합니다.

+ 첫 번째 인수로 유저 고유 식별자를 전달하면 됩니다.
+ 두 번째 인수로 조회 시작 날짜를 전달하면 됩니다.  
  비어 있는 경우, 현재 시간을 기준으로 매치 리스트를 조회합니다.  
  > (내부에서 [DateTime.ToUniversalTime](https://docs.microsoft.com/ko-kr/dotnet/api/system.datetime.touniversaltime?view=netcore-3.1) 메서드를 사용해 UTC로 변환하므로, 변환을 안해도 됩니다.)  

  **1.0.5버전부터 UTC로 직접 변환해서 넘겨주셔야 합니다.**
+ 세 번째 인수로 조회 종료 날짜를 전달하면 됩니다.  
  > (내부에서 [DateTime.ToUniversalTime](https://docs.microsoft.com/ko-kr/dotnet/api/system.datetime.touniversaltime?view=netcore-3.1) 메서드를 사용해 UTC로 변환하므로, 변환을 안해도 됩니다.)  

  **1.0.5버전부터 UTC로 직접 변환해서 넘겨주셔야 합니다.**
+ 네 번째 인수로 최근 매치 기준으로 `N`만큼 건너뛴 후 조회를 시작하게 됩니다.  
  `N`을 전달하면 됩니다.
+ 다섯 번째 인수로 가져올 매치 수를 전달하면 됩니다.
+ 여섯 번째 인수로 게임 모드를 string 배열 형태로 전달하면 됩니다.  
  (게임 모드는 `metadata.zip > gameType.json`에서 확인하실 수 있습니다.)
  ### 반환값
  유저 매치 리스트가 있는 `MatchResponse` 객체의 인스턴스를 반환합니다.
```cs
    /// <summary>
    /// 해당 플레이어의 여러 매치 정보
    /// </summary>
    public class MatchResponse

    {
        /// <summary>
        /// 라이더명
        /// </summary>
        [JsonPropertyName(name: "nickName")]
        public string NickName { get; set; }
        /// <summary>
        /// 매치 정보 목록
        /// </summary>
        [JsonPropertyName(name: "matches")]
        public List<Match> Matches { get; set; }
    }
    public class Match

    {
        /// <summary>
        /// 매치 종류
        /// </summary>
        [JsonPropertyName(name: "matchType")]
        public string MatchType { get; set; }
        /// <summary>
        /// 매치 상세 정보 목록 
        /// </summary>
        [JsonPropertyName(name: "matches")]
        public List<MatchInfo> Matches { get; set; }
    }
    /// <summary>
    /// 매치 정보
    /// </summary>
    public class MatchInfo

    {
        /// <summary>
        /// 유저 고유 식별자
        /// </summary>
        [JsonPropertyName(name: "accountNo")]
        public string AccountNo { get; set; }
        /// <summary>
        /// 매치 고유 식별자
        /// </summary>
        [JsonPropertyName(name: "matchId")]
        public string MatchId { get; set; }
        /// <summary>
        /// 매치 종류
        /// </summary>
        [JsonPropertyName(name: "matchType")]
        public string MatchType { get; set; }
        /// <summary>
        /// 팀 종류
        /// </summary>
        [JsonPropertyName(name: "teamId")]
        public TeamId TeamId { get; set; }
        /// <summary>
        /// 사용한 캐릭터
        /// </summary>
        [JsonPropertyName(name: "character")]
        public string Character { get; set; }
        /// <summary>
        /// 승리시 true, 그렇지 않으면 false
        /// </summary>
        [JsonConverter(typeof(StringBoolToBoolConverter))]
        [JsonPropertyName(name: "matchResult")]
        public bool MatchResult { get; set; }

        //public string SeasonType { get; set; }

        /// <summary>
        /// 게임 시작 시간
        /// </summary>
        [JsonPropertyName(name: "startTime")]
        public DateTime StartTime { get; set; }
        /// <summary>
        /// 게임 종료 시간
        /// </summary>
        [JsonPropertyName(name: "endTime")]
        public DateTime EndTime { get; set; }


        ///// <summary>
        ///// 게임 진행 시간, 항상 1등 기록 + 10초 값임
        ///// </summary>

        //public DateTime PlayTime { get; set; }

        /// <summary>
        /// 채널 명
        /// </summary>
        [JsonPropertyName(name: "channelName")]

        public string ChannelName { get; set; }
        /// <summary>
        /// 트랙 고유 식별자
        /// </summary>
        [JsonPropertyName(name: "trackId")]
        public string TrackId { get; set; }
        /// <summary>
        /// 참가한 유저 수
        /// </summary>
        [JsonPropertyName(name: "playerCount")]
        public int PlayerCount { get; set; }
        /// <summary>
        /// 조회한 유저의 정보
        /// </summary>
        [JsonPropertyName(name: "player")]
        public Player Player { get; set; }
    }
    /// <summary>
    /// 팀(블루 또는 레드) 정보
    /// </summary>
    public class Team

    {
        /// <summary>
        /// 팀전일 경우 Red or Blue, 개인전이면 Solo
        /// </summary>
        [JsonPropertyName(name: "teamId")]
        public TeamId Type { get; set; }

        /// <summary>
        /// 해당 팀의 플레이어 정보 리스트
        /// </summary>
        [JsonPropertyName(name: "players")]
        public List<Player> Players { get; set; }
    }
    /// <summary>
    /// 해당 매치의 플레이어 정보
    /// </summary>
    public class Player

    {
        /// <summary>
        /// 사용한 캐릭터
        /// </summary>
        [JsonPropertyName(name: "character")]
        public string Character { get; set; }
        /// <summary>
        /// 탑승하고 있는 카트바디
        /// </summary>
        [JsonPropertyName(name: "kart")]
        public string Kart { get; set; }
        /// <summary>
        /// 플레이어의 라이센스
        /// </summary>
        [JsonPropertyName(name: "rankinggrade2")]
        public License License { get; set; }
        /// <summary>
        /// 사용하고 있는 펫
        /// </summary>
        [JsonPropertyName(name: "pet")]
        public string Pet { get; set; }
        /// <summary>
        /// 사용하고 있는 플라잉 펫
        /// </summary>
        [JsonPropertyName(name: "flyingPet")]
        public string FlyingPet { get; set; }
        /// <summary>
        /// 탑승하고 있는 카트바디의 엔진 파츠(9 엔진 이하)
        /// </summary>
        [JsonPropertyName(name: "partsEngine")]
        public string PartsEngine { get; set; }
        /// <summary>
        /// 탑승하고 있는 카트바디의 핸들 파츠(9 엔진 이하)
        /// </summary>
        [JsonPropertyName(name: "partsHandle")]
        public string PartsHandle { get; set; }
        /// <summary>
        /// 탑승하고 있는 카트바디의 휠 파츠(9 엔진 이하)
        /// </summary>
        [JsonPropertyName(name: "partsWheel")]
        public string PartsWheel { get; set; }
        /// <summary>
        /// 탑승하고 있는 카트바디의 킷 파츠(9 엔진 이하)
        /// </summary>
        [JsonPropertyName(name: "partsKit")]
        public string PartsKit { get; set; }
        /// <summary>
        /// 현재 매치에서 플레이어 순위
        /// </summary>
        [JsonConverter(typeof(StringIntToIntConverter))]
        [JsonPropertyName(name: "matchRank")]
        public int MatchRank { get; set; }
        /// <summary>
        /// 현재 매치의 승리 여부
        /// </summary>
        [JsonConverter(typeof(StringBoolToBoolConverter))]
        [JsonPropertyName(name: "matchWin")]
        public bool MatchWin { get; set; }
        /// <summary>
        /// 현재 매치의 기록
        /// </summary>
        [JsonConverter(typeof(StringToTimeSpanConverter))]
        [JsonPropertyName(name: "matchTime")]
        public TimeSpan MatchTime { get; set; }
        /// <summary>
        /// 리타이어 여부
        /// </summary>
        [JsonConverter(typeof(StringBoolToBoolConverter))]
        [JsonPropertyName(name: "matchRetired")]
        public bool MatchRetired { get; set; }
        //public string rankinggrade2 { get; set; }
        /// <summary>
        /// 플레이어 이름
        /// </summary>
        [JsonPropertyName(name: "characterName")]
        public string CharacterName { get; set; }
    }
```
### 예시
```cs
using Kartrider.API;
using Kartrider.API.Model;
using System;
namespace test
{
    class Program
    {
        static void Main(string[] args)
        {
            Metadata metadata = new Metadata(true);
            KartAPI kartAPI = new KartAPI("");
            MatchResponse matchResponse =  kartAPI.GetMatchesByAccessId("302575272",null, null,0,5,new string[]{
                "effd66758144a29868663aa50e85d3d95c5bc0147d7fdb9802691c2087f3416e" //스피드 팀전
                }); //가장 최근 매치부터 스피드 팀전 매치 5판 조회

            metadata.HashToString(matchResponse,"알 수 없음"); //HashID를 읽을 수 있는 문자열로 변경

            Console.WriteLine("플레이어 이름: " + matchResponse.NickName+"\n");
            foreach(Match matchesByType in matchResponse.Matches)
            {
                Console.WriteLine("게임모드: " + matchesByType.MatchType);
                Console.WriteLine("==========");
                foreach(MatchInfo matchInfo in matchesByType.Matches)
                {
                    Console.WriteLine("유저 고유 식별자: " + matchInfo.AccountNo);
                    Console.WriteLine("채널 이름: " + matchInfo.ChannelName);
                    Console.WriteLine("매치 고유 식별자: " + matchInfo.MatchId);
                    Console.WriteLine("승리 여부: " + matchInfo.MatchResult.ToString());
                    Console.WriteLine("게임 모드: " + matchInfo.MatchType);
                    Console.WriteLine("참가한 유저 수: " + matchInfo.PlayerCount);
                    Console.WriteLine("트랙 이름: " + matchInfo.TrackId);
                    Console.WriteLine("게임 시작 시간: " + matchInfo.StartTime);
                    Console.WriteLine("게임 종료 시간: " + matchInfo.EndTime);
                    Console.WriteLine("해당 매치에서 사용한 캐릭터: " + matchInfo.Character);

                    Console.WriteLine("해당 매치에서 사용한 플라잉 펫: " + matchInfo.Player.FlyingPet);
                    Console.WriteLine("해당 매치에서 사용한 카트바디: " + matchInfo.Player.Kart);
                    Console.WriteLine("해당 매치에서 사용한 펫: " + matchInfo.Player.Pet);
                    Console.WriteLine("라이센스: " + matchInfo.Player.License);
                    Console.WriteLine("해당 매치에서 순위: " + matchInfo.Player.MatchRank);
                    Console.WriteLine("해당 매치에서 리타이어 여부: " + matchInfo.Player.MatchRetired);
                    Console.WriteLine($"해당 매치 레코드: { matchInfo.Player.MatchTime.Minutes}분{ matchInfo.Player.MatchTime.Seconds}초{ matchInfo.Player.MatchTime.Milliseconds}");
                    Console.WriteLine("\n");
                }
                Console.WriteLine("==========");
            }

        }
    }
}
/* 출력 결과
플레이어 이름: TTEESSTT

게임모드: 스피드 팀전
==========
유저 고유 식별자: 302575272
채널 이름: speedTeamFastest
매치 고유 식별자: 01df001774c52812
승리 여부: False
게임 모드: 스피드 팀전
참가한 유저 수: 7
트랙 이름: abyss_R04
게임 시작 시간: 2020-11-06 오후 1:34:26
게임 종료 시간: 2020-11-06 오후 1:36:16
해당 매치에서 사용한 캐릭터: 디지니
해당 매치에서 사용한 플라잉 펫: 플라잉 미사일 골드
해당 매치에서 사용한 카트바디: 흑기사 X
해당 매치에서 사용한 펫: 알 수 없음
라이센스: None
해당 매치에서 순위: 4
해당 매치에서 리타이어 여부: False
해당 매치 레코드: 1분32초943


유저 고유 식별자: 302575272
채널 이름: speedTeamFastest
매치 고유 식별자: 02010017b0f1c157
승리 여부: True
게임 모드: 스피드 팀전
참가한 유저 수: 8
트랙 이름: 월드 두바이 다운타운
게임 시작 시간: 2020-10-07 오전 7:02:26
게임 종료 시간: 2020-10-07 오전 7:04:37
해당 매치에서 사용한 캐릭터: 디지니
해당 매치에서 사용한 플라잉 펫: 플라잉 미사일 골드
해당 매치에서 사용한 카트바디: 흑기사 X
해당 매치에서 사용한 펫: 알 수 없음
라이센스: None
해당 매치에서 순위: 1
해당 매치에서 리타이어 여부: False
해당 매치 레코드: 1분48초94


유저 고유 식별자: 302575272
채널 이름: speedTeamFastest
매치 고유 식별자: 02010017b0efa09a
승리 여부: True
게임 모드: 스피드 팀전
참가한 유저 수: 6
트랙 이름: 신화 신들의 세계
게임 시작 시간: 2020-10-07 오전 7:00:07
게임 종료 시간: 2020-10-07 오전 7:01:55
해당 매치에서 사용한 캐릭터: 디지니
해당 매치에서 사용한 플라잉 펫: 플라잉 미사일 골드
해당 매치에서 사용한 카트바디: 흑기사 X
해당 매치에서 사용한 펫: 알 수 없음
라이센스: None
해당 매치에서 순위: 3
해당 매치에서 리타이어 여부: False
해당 매치 레코드: 1분30초726


유저 고유 식별자: 302575272
채널 이름: speedTeamFastest
매치 고유 식별자: 032f0017b0c1448f
승리 여부: True
게임 모드: 스피드 팀전
참가한 유저 수: 8
트랙 이름: abyss_R04
게임 시작 시간: 2020-10-07 오전 6:09:29
게임 종료 시간: 2020-10-07 오전 6:11:11
해당 매치에서 사용한 캐릭터: 디지니
해당 매치에서 사용한 플라잉 펫: 플라잉 미사일 골드
해당 매치에서 사용한 카트바디: 흑기사 X
해당 매치에서 사용한 펫: 알 수 없음
라이센스: None
해당 매치에서 순위: 1
해당 매치에서 리타이어 여부: False
해당 매치 레코드: 1분22초726


유저 고유 식별자: 302575272
채널 이름: speedTeamFastest
매치 고유 식별자: 032f0017b0bf0ec3
승리 여부: True
게임 모드: 스피드 팀전
참가한 유저 수: 8
트랙 이름: 쥐라기 공룡 무덤
게임 시작 시간: 2020-10-07 오전 6:07:04
게임 종료 시간: 2020-10-07 오전 6:09:02
해당 매치에서 사용한 캐릭터: 디지니
해당 매치에서 사용한 플라잉 펫: 플라잉 미사일 골드
해당 매치에서 사용한 카트바디: 흑기사 X
해당 매치에서 사용한 펫: 알 수 없음
라이센스: None
해당 매치에서 순위: 2
해당 매치에서 리타이어 여부: False
해당 매치 레코드: 1분38초469


==========

*/
```