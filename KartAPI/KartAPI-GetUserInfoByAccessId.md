## UserInfo GetUserInfoByAccessId(string)
유저 고유 식별자로 유저의 정보를 조회합니다.
+ 첫 번째 인수로 유저 고유 식별자를 전달하면 됩니다.
### 반환값
유저 고유 식별자, 닉네임, 레벨 필드가 있는 `UserInfo` 객체의 인스턴스를 반환합니다.
```cs
    public class UserInfo
    {
        /// <summary>
        /// 유저 고유 식별자 
        /// </summary>
        [JsonPropertyName(name: "accessId")]
        public string AccessId { get; set; }
        /// <summary>
        /// 라이더명
        /// </summary>
        [JsonPropertyName(name: "name")]
        public string Nickname { get; set; }
        /// <summary>
        /// 유저 레벨
        /// </summary>
        [JsonPropertyName(name: "level")]
        public int Level { get; set; }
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
            KartAPI kartAPI = new KartAPI("API KEY");
            UserInfo userInfo =  kartAPI.GetUserInfoByAccessId("302575272");
            Console.WriteLine("유저 고유 식별자: "+userInfo.AccessId);
            Console.WriteLine("닉네임: " + userInfo.Nickname);
            Console.WriteLine("레벨: " + userInfo.Level); 
        }
    }
}
/* 출력 결과
유저 고유 식별자: 302575272
닉네임: TTEESSTT
레벨: 40
*/
```