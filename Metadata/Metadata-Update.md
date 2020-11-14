## void Update(string, bool=false)
특정 메타데이터 압축 파일의 데이터를 기반으로 메타데이터를 업데이트합니다.
+ 첫 번째 인수로 파일 이름과 확장자를 포함한 경로를 전달하면 됩니다.
+ 두 번째 인수로 업데이트 후 파일을 삭제할 것인지에 대한 여부를 전달하면 됩니다.

### 반환값
없음

### 예시
```cs
using Kartrider.API;
using System;
namespace test
{
    class Program
    {
        static void Main(string[] args)
        {
            Metadata metadata = new Metadata(false);
            KartAPI.DownloadMetadata("metadata.zip");
            metadata.Update("metadata.zip",true); //업데이트 후 metadata.zip 삭제
            string value = metadata[MetadataType.Character, "4c139477f1eef41ec9a1c7c50319c6f391abb074fa44242eb7a143007e7f7720"];
            //character.json에서 4c139477f1eef41ec9a1c7c50319c6f391abb074fa44242eb7a143007e7f7720키
            Console.WriteLine(value); //황금우비 배찌
        }
    }
}
```

## void Update(byte[])
특정 메타데이터 압축 파일의 데이터를 기반으로 메타데이터를 업데이트합니다.
+ 첫 번째 인수로 메타데이터 압축 파일의 대한 `byte[]`를 전달하면 됩니다.

### 반환값
없음

### 예시
```cs
using Kartrider.API;
using System;
using System.IO;

namespace test
{
    class Program
    {
        static void Main(string[] args)
        {
            Metadata metadata = new Metadata(false);
            KartAPI.DownloadMetadata("metadata.zip");
            byte[] bytes = File.ReadAllBytes("metadata.zip");
            metadata.Update(bytes); //업데이트
            string value = metadata[MetadataType.Character, "4c139477f1eef41ec9a1c7c50319c6f391abb074fa44242eb7a143007e7f7720"];
            //character.json에서 4c139477f1eef41ec9a1c7c50319c6f391abb074fa44242eb7a143007e7f7720키
            Console.WriteLine(value); //황금우비 배찌
        }
    }
}
```
## void Update(FileInfo)
특정 Json파일의 데이터를 기반으로 특정 메타데이터를 업데이트합니다.

+ 첫 번째 인수로 Json파일에 대한 FileInfo 클래스를 전달하면 됩니다.  
  (**파일명**에 따라 자동으로 업데이트합니다. 파일명을 바꾼다면 업데이트가 불가능합니다.)

### 반환값
없음

### 예시
```cs
using Kartrider.API;
using System;
using System.IO;
using System.IO.Compression;

namespace test
{
    class Program
    {
        static void Main(string[] args)
        {
            Metadata metadata = new Metadata(false);
            KartAPI.DownloadMetadata("metadata.zip");
            ZipFile.ExtractToDirectory("metadata.zip", "metadata");
            string jsonFile = Path.Combine("metadata", "character.json");
            metadata.Update(new FileInfo(jsonFile)); //업데이트
            string value = metadata[MetadataType.Character, "4c139477f1eef41ec9a1c7c50319c6f391abb074fa44242eb7a143007e7f7720"];
            //character.json에서 4c139477f1eef41ec9a1c7c50319c6f391abb074fa44242eb7a143007e7f7720키
            Console.WriteLine(value); //황금우비 배찌
        }
    }
}
```