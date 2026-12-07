PE FILE FORMAT

VA & RVA
VA(Virtual Adress)는 프로세스 가상 메모리의 절대주소를 말하며 RVA(Relative Virtual Adress)는 어느 기준 위치(ImageBase)에서부터의 상대 주소를 말한다.


RVA + ImageBase = VA


PE헤더 내의 정보는 RVA 형태로 된것이 많다. PE파일이 프로세스 가상 메모리의 특정 위치에 다른 PE파일(DLL)이 로딩되어 있을 수 있다.


그럴때 재배치(Relocation) 과정을 통해 다른 위치에 로딩되어야하는데, PE헤더 정보들이 VA(Virtual Address, 절대주소)로 되어있다면 정상적인 엑세스가 이루어지지않을것이다.

그러므로 RVA(Relative Virtual Address, 상대주소)로 해두면 Relocation이 발생해도 기준 위치에 대한 상대주소가 변하지 않기때문에 문제없이 원하는 정보에 엑세스 가능

PE Header


DOS Header
```C
typedef struct _IMAGE_DOS_HEADER {     
    WORD   e_magic;          // DOS signature : 4D5A ("MZ")
    WORD   e_cblp;                     
    WORD   e_cp;                       
    WORD   e_crlc;                     
    WORD   e_cparhdr;                  
    WORD   e_minalloc;                 
    WORD   e_maxalloc;                 
    WORD   e_ss;                       
    WORD   e_sp;                       
    WORD   e_csum;                     
    WORD   e_ip;                       
    WORD   e_cs;                       
    WORD   e_lfarlc;                   
    WORD   e_ovno;                     
    WORD   e_res[4];                   
    WORD   e_oemid;                    
    WORD   e_oeminfo;                  
    WORD   e_res2[10];                  
    LONG   e_lfanew;         // offset to NT header 
  } IMAGE_DOS_HEADER, *PIMAGE_DOS_HEADER;
```

여기서 중요한 멤버는 e_magic과 e_lfanew이다.

e_magic : DOS signature (4D5A => MZ / exe, pdf등 파일 확장자마다 signature가 다르다.)

e_lfanew : NT header의 위치를 표시 (이 값이 가리키는 위치에 NT Header[IMAGE_NT_HEADER] 구조체가 존재해야함)

DOS Stub의 존재여부는 옵션이며 크기도 일정하지 않음(DOS stub이 없어도 파일 실행에는 문제가 없음)

NT Header
```C
typedef struct _IMAGE_NT_HEADERS {
    DWORD                   Signature;
    IMAGE_FILE_HEADER       FileHeader;
    IMAGE_OPTIONAL_HEADER32 OptionalHeader; // 64비트에서는 IMAGE_OPTIONAL_HEADER64
} IMAGE_NT_HEADERS32, *PIMAGE_NT_HEADERS32;
```
첫 멤버는 signature로 (5045 => PE)


두번째 멤버는 IMAGE_FILE_HEADER 구조체
```C
typedef struct _IMAGE_FILE_HEADER {
    WORD  Machine;
    WORD  NumberOfSections;
    DWORD TimeDateStamp;
    DWORD PointerToSymbolTable;
    DWORD NumberOfSymbols;
    WORD  SizeOfOptionalHeader;
    WORD  Characteristics;
} IMAGE_FILE_HEADER, *PIMAGE_FILE_HEADER;
```
중요 4개 멤버(정확히 세팅되어 있지 않으면 파일 정상 실행 X)

1. Machine : 어떤 아키텍처에서 실행될지 나타내는 멤버, CPU 아키텍처에 따라 고유한값을 갖도록 정의
2. NumberOfSections : PE파일 내 존재하는 섹션갯수(x86, x64에 따라 달라지는 점이 있음)
3. SizeOfOptionalHeader : IMAGE_OPTIONAL_HEADER(32, 64) 구조체의 크기를 나타냄, x86/x64 플랫폼간 구조체가 조금씩 다름
4. Characteristics : 파일의 속성을 나타내는값으로, 파일의 정보들을 bit OR 형식으로 나타낸다.

TimeDateStamp는 빌드 시간을 나타낸값이다.

세번째 멤버는 IMAGE_OPTIONAL_HEADER32 구조체
```C
typedef struct _IMAGE_OPTIONAL_HEADER {
  WORD                 Magic;
  BYTE                 MajorLinkerVersion;
  BYTE                 MinorLinkerVersion;
  DWORD                SizeOfCode;
  DWORD                SizeOfInitializedData;
  DWORD                SizeOfUninitializedData;
  DWORD                AddressOfEntryPoint;
  DWORD                BaseOfCode;
  DWORD                BaseOfData;
  DWORD                ImageBase;
  DWORD                SectionAlignment;
  DWORD                FileAlignment;
  WORD                 MajorOperatingSystemVersion;
  WORD                 MinorOperatingSystemVersion;
  WORD                 MajorImageVersion;
  WORD                 MinorImageVersion;
  WORD                 MajorSubsystemVersion;
  WORD                 MinorSubsystemVersion;
  DWORD                Win32VersionValue;
  DWORD                SizeOfImage;
  DWORD                SizeOfHeaders;
  DWORD                CheckSum;
  WORD                 Subsystem;
  WORD                 DllCharacteristics;
  DWORD                SizeOfStackReserve;
  DWORD                SizeOfStackCommit;
  DWORD                SizeOfHeapReserve;
  DWORD                SizeOfHeapCommit;
  DWORD                LoaderFlags;
  DWORD                NumberOfRvaAndSizes;
  IMAGE_DATA_DIRECTORY DataDirectory[IMAGE_NUMBEROF_DIRECTORY_ENTRIES];
} IMAGE_OPTIONAL_HEADER32, *PIMAGE_OPTIONAL_HEADER32;
```

중요멤버는 아래와 같다.
1. Magic : PE32는 0x10B, PE32+는 0x20B 이 값을 보고 이후 멤버의 해석방식 결정
2. AddressOfEntryPoint : EP(Entry Point)의 RVA(Relactive Virtual Address)값을 갖고있다. (.text 섹션의 시작 RVA일수도있지만 아닐수도 있음, 처음 실행되는 RVA를 의미할뿐임)
3. ImageBase : 윈도우로더가 PE파일을 메모리에 로드할때 가상 주소 공간의 시작 주소를 의미, 프로그램 전체를 메모리에 어디서부터 배치할지를 링커가 써두는값(ASLR이 꺼져있다면 가능한 이 주소에 그대로 적재함)
4. SectionAlignment / FileAlignment : 파일에서 섹션의 최소단위를 나타내는것(FileAlignment), 섹션의 최소단위를 나타내는것(SectionAlignment) 섹션마다 권한을 다르게하여 개별페이지로 보호(rxw)를 할 수 있음 파일/메모리의 섹션크기는 반드시 각각 FileAligument/SectionAligument의 배수가 되어야한다.
5. SizeOfImage : PE파일이 메모리에 로딩되었을때 가상 메모리에서 PE Image가 차지하는 크기를 나타냄
6. SizeOfHeaders : PE헤더 전체 크기를 나타낸다. Filealignment의 배수여야함, 이후 첫 섹션의 RAW 데이터가 시작되는 위치와 일관성 점검
7. Subsystem : 윈도우 로더는 이 값을 읽어 해당 프로세스를 어느 서브시스템 프로세스와 연계할지 결정 GUI라면 윈도우 메시지큐 등을 줌
8. NumberOfRvaAndSizes : IMAGE_DATA_DIRECTORY 배열의 요소 개수를 나타냄 일반적으론 0x10으로 고정
9. DataDirectory는 IMAGE_DATA_DIRCTORY 구조체의 배열로 배열의 각 항목마다 정의된 값을 가진다.(0 ~ 0xF까지 배열이 있으며, 0/1/2/9가 좀 중요함)

BaseOfCode

BaseOfData

MajorSubsystemVersion

DllCharacteristics


IMAGE_SECTION_HEADER
```C
typedef struct _IMAGE_SECTION_HEADER {
  BYTE  Name[IMAGE_SIZEOF_SHORT_NAME];
  union {
    DWORD PhysicalAddress;
    DWORD VirtualSize;
  } Misc;
  DWORD VirtualAddress;
  DWORD SizeOfRawData;
  DWORD PointerToRawData;
  DWORD PointerToRelocations;
  DWORD PointerToLinenumbers;
  WORD  NumberOfRelocations;
  WORD  NumberOfLinenumbers;
  DWORD Characteristics;
} IMAGE_SECTION_HEADER, *PIMAGE_SECTION_HEADER;
```

중요멤버는 아래와 같다.
1. VirtualSize : 섹션이 메모리에 올라갔을때 실제로 점유할 수 있는 바이트 수
2. VirtualAddress : 메모리에서 섹션의 시작주소(SectionAlignment의 배수여야함)
3. SizeOfRawData : 파일에서 섹션이 차지하는 크기
4. PointerToRawData : 파일에서 섹션의 시작 위치
5. Characteristics : 섹션의 속성(bit OR)

중요 멤버의 값이 이상한값으로 변경되면 파일은 실행되지않는다.

SECTION별 용도
.text : CPU가 실행할 기계어 코드가 담긴 영역
.rdata : 변경되지 않는 상수나 테이블처럼 읽기 전용 데이터가 모여있는 영역
.data : 초기값이 있는 전역, 정적 변수가 저장되는 영역
.rsrc : 아이콘, 비트맵, 대화상자처럼 프로그램 리소스가 트리 구조로 저장된 영역
.reloc : 실제 로드 주소가 바뀔 때 절대 주소를 한꺼번에 고쳐주는 재배치 정보가 들어 있는 표다.

![image](./PE-file-32-image/PE_FORMAT_view.jpg)

참조 : https://kj0on.tistory.com/21#3-3._IMAGE_NT_HEADERS