## KartAPI(string)
+ 첫 번째 인수로 **API 키**를 전달해야 합니다.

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
        }
    }
}

```