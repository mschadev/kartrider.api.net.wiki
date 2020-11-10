## MatchDetail GetMatchDetail(string)
매치 고유 식별자로 매치 정보를 조회합니다.
+ 첫 번째 인수로 매치 고유 식별자를 전달하면 됩니다.

### 반환값
매치 상세 정보가 있는 `MatchDetail` 객체의 인스턴스를 반환합니다.
```cs
    /// <summary>
    /// 게임 속도
    /// </summary>
    [JsonConverter(typeof(JsonStringEnumMemberConverter))]
    public enum GameSpeed
    {
        /// <summary>
        /// 빠름
        /// </summary>
        [EnumMember(Value = "0")]
        Fast,
        /// <summary>
        /// 매우빠름
        /// </summary>
        [EnumMember(Value = "1")]
        Fastest,
        /// <summary>
        /// 가장 빠름
        /// </summary>
        [EnumMember(Value = "2")]
        Fastest2Enchant,
        /// <summary>
        /// 보통
        /// </summary>
        [EnumMember(Value = "3")]
        Normal,
        /// <summary>
        /// 무한 부스터
        /// </summary>
        [EnumMember(Value = "0")]
        Infinit
    }
    /// <summary>
    /// 특정 매치에 대한 정보
    /// </summary>
    public class MatchDetail

    {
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
        /// 게임 결과(블루팀 승리 or 레드팀 승리), 개인전인 경우 Solo를 반환
        /// </summary>
        [JsonPropertyName(name: "matchResult")]
        public TeamId MatchResult { get; set; }
        /// <summary>
        /// 게임 스피드 모드
        /// </summary>
        [JsonPropertyName(name: "gameSpeed")]
        public GameSpeed GameSpeed { get; set; }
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
        /// <summary>
        /// 게임 진행 시간, 항상 1등 기록 + 10초 값임
        /// </summary>
        [JsonPropertyName(name: "playTime")]
        public int PlayTime { get; set; }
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
        /// 참가한 팀 목록(팀전일 경우에만, 그렇지 않으면 null)
        /// </summary>
        [JsonPropertyName(name: "teams")]
        public List<Team> Teams { get; set; }
        /// <summary>
        /// 참가한 플레이어 목록(개인전인 경우에만, 그렇지 않으면 null)
        /// </summary>
        [JsonPropertyName(name: "players")]
        public List<Player> Players { get; set; }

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
    /// 팀 종류
    /// </summary>
    [JsonConverter(typeof(JsonStringEnumMemberConverter))]
    public enum TeamId
    {
        /// <summary>
        /// 개인전일때만
        /// </summary>
        [EnumMember(Value = "0")]
        Solo,
        /// <summary>
        /// 레드 팀 승리
        /// </summary>
        [EnumMember(Value = "1")]
        Red,
        /// <summary>
        /// 블루 팀 승리
        /// </summary>
        [EnumMember(Value = "2")]
        Blue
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
using System.Collections.Generic;
using System.Runtime.InteropServices;

namespace test
{
    class Program
    {
        static void Main(string[] args)
        {
            Metadata metadata = new Metadata(true);
            KartAPI kartAPI = new KartAPI("API KEY");
            MatchDetail matchDetail = kartAPI.GetMatchDetail("01ef001a880b7652");
            metadata.HashToString(ref matchDetail);
            Console.WriteLine("채널 이름: " +matchDetail.ChannelName);
            Console.WriteLine("게임 스피드: " +matchDetail.GameSpeed);
            Console.WriteLine("매치 고유 식별자: " +matchDetail.MatchId);
            Console.WriteLine("게임 승리 팀: " +matchDetail.MatchResult);
            Console.WriteLine("매치 종류: " +matchDetail.MatchType);
            Console.WriteLine("게임 진행 시간: " +matchDetail.PlayTime+"초");
            Console.WriteLine("게임 시작 시간: " +matchDetail.StartTime);
            Console.WriteLine("게임 종료 시간: " +matchDetail.EndTime);
            Console.WriteLine("트랙 이름: " +matchDetail.TrackId);
            Console.WriteLine();
            if(matchDetail.MatchResult == TeamId.Solo) //개인전이면
            {
                foreach(Player player in matchDetail.Players)
                {
                    PrintPlayer(player);
                }
            }
            else
            {
                foreach(Team team in matchDetail.Teams)
                {
                    Console.WriteLine("팀: " + team.Type);
                    foreach(Player player in team.Players)
                    {
                        PrintPlayer(player);
                    }
                    Console.WriteLine();
                }
            }
        }
        static void PrintPlayer(Player player)
        {
            Console.WriteLine("플레이어 이름: " + player.CharacterName);
            Console.WriteLine("사용한 캐릭터: " + player.Character);
            Console.WriteLine("사용한 플라잉 펫: " + player.FlyingPet);
            Console.WriteLine("사용한 카트바디: " + player.Kart);
            Console.WriteLine("사용한 카트바디: " + player.Pet);
            Console.WriteLine("엔진 파츠: " + player.PartsEngine);
            Console.WriteLine("엔진 핸들: " + player.PartsHandle);
            Console.WriteLine("엔진 킷: " + player.PartsKit);
            Console.WriteLine("엔진 휠: " + player.PartsWheel);
            Console.WriteLine("라이센스: " + player.License);
            Console.WriteLine("순위: " + player.MatchRank);
            Console.WriteLine("리타이어 여부: " + player.MatchRetired);
            Console.WriteLine($"레코드: {player.MatchTime.Minutes}분{player.MatchTime.Seconds}초{player.MatchTime.Milliseconds}");
            Console.WriteLine();
        }
    }
}
/* 출력 결과
채널 이름: speedTeamInfinit
게임 스피드: Infinit
매치 고유 식별자: 01ef001a880b7652
게임 승리 팀: Red
매치 종류: 스피드 팀전
게임 진행 시간: 76초
게임 시작 시간: 2020-11-10 오전 7:16:38
게임 종료 시간: 2020-11-10 오전 7:18:05
트랙 이름: 빌리지 운하

팀: Blue
플레이어 이름: 반쪽짜리처람
사용한 캐릭터: 다오
사용한 플라잉 펫: 플라잉 만두 기사
사용한 카트바디: 비트 X
사용한 카트바디:
엔진 파츠:
엔진 핸들:
엔진 킷:
엔진 휠:
라이센스: L3
순위: 8
리타이어 여부: False
레코드: 1분14초27

플레이어 이름: 플성민
사용한 캐릭터: 고양이 디지니
사용한 플라잉 펫: 플라잉 미사일 골드
사용한 카트바디: 드래곤 세이버 X
사용한 카트바디: 코코 펫
엔진 파츠:
엔진 핸들:
엔진 킷:
엔진 휠:
라이센스: L3
순위: 6
리타이어 여부: False
레코드: 1분9초909

플레이어 이름: 황금기사XLEE
사용한 캐릭터: 머구리
사용한 플라잉 펫:
사용한 카트바디: 황금기사 X
사용한 카트바디:
엔진 파츠:
엔진 핸들:
엔진 킷:
엔진 휠:
라이센스: L3
순위: -1
리타이어 여부: False
레코드: 0분0초0


팀: Red
플레이어 이름: 운하루페돼지
사용한 캐릭터: 샤인
사용한 플라잉 펫:
사용한 카트바디: 플라즈마 X PT
사용한 카트바디: 노란 배찌
엔진 파츠:
엔진 핸들:
엔진 킷:
엔진 휠:
라이센스: None
순위: 4
리타이어 여부: False
레코드: 1분7초699

플레이어 이름: 현일맨코디장
사용한 캐릭터: 배찌
사용한 플라잉 펫: 플라잉 미사일 골드
사용한 카트바디: 드래곤 세이버 X
사용한 카트바디:
엔진 파츠:
엔진 핸들:
엔진 킷:
엔진 휠:
라이센스: L3
순위: 5
리타이어 여부: False
레코드: 1분8초371


*/
```