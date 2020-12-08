## 예외 처리
> 참고: Kartrider.API 1.0.5부터 지원됩니다.

KartAPI 클래스 인스턴스 메서드를 호출 후 200외에 상태 코드가 반환된다면, [KartApiRequestException](https://github.com/zxc010613/kartrider.api.net/blob/main/Kartrider.API/Exceptions/KartApiRequestException.cs)가 반환됩니다.

### 예
```cs
using Kartrider.API;
using Kartrider.API.Exceptions;
using Kartrider.API.Model;
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Runtime.InteropServices;
using System.Threading.Tasks;

namespace test
{
    class Program
    {
        static void Main(string[] args)
        {
            KartApi kartAPI = new KartApi("API 키");
            try
            {
                kartAPI.GetUserInfoByNickname("asdasdasdasd");
            }
            //When은 C# 6.0부터(https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/when#when-in-a-catch-statement)
            catch(KartApiRequestException e) when(e.StatusCode == KartApiStatusCode.NotFound) // 해당 플레이어가 없을 때
            {
                Console.WriteLine("상태 코드: " + e.StatusCode);
                Console.WriteLine("쿼리: " + e.QueryParameter);
                Console.WriteLine("API 키 뒷자리에서 10자리만 자른 값: " + e.APIKey);
            }
        }
    }
}
```