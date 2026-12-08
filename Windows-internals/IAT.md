# IAT (Import Address Table)

**IAT**는 Windows 프로그램이 어떤 라이브러리의 어떤 함수를 사용하는지 기술한 테이블이다.

## 0. 사전 지식: RVA → RAW 변환

```
RAW = RVA - Section.VirtualAddress + Section.PointerToRawData
```

이 개념을 숙지하고 있어야 아래 내용을 잘 따라올 수 있다.

이 글의 예제에서 따라갈 Import 관련 데이터는 `.rdata` 섹션에 있고, `VirtualAddress = 0xE000`, `PointerToRawData = 0xD400`이다. 즉 **RAW = RVA - 0xC00**이다.

> 예제 파일은 64비트(PE32+) 실행 파일이다.

## 1. Import Directory 찾기

시작점은 `IMAGE_OPTIONAL_HEADER`의 마지막 멤버인 `DataDirectory`이다.

```c
typedef struct _IMAGE_OPTIONAL_HEADER64 {
    // ... 생략 ...
    DWORD                NumberOfRvaAndSizes;
    IMAGE_DATA_DIRECTORY DataDirectory[IMAGE_NUMBEROF_DIRECTORY_ENTRIES];
} IMAGE_OPTIONAL_HEADER64, *PIMAGE_OPTIONAL_HEADER64;
```

`IMAGE_DATA_DIRECTORY` 구조체의 정의는 다음과 같다.

```c
typedef struct _IMAGE_DATA_DIRECTORY {
    DWORD VirtualAddress;   // 해당 테이블의 RVA
    DWORD Size;             // 해당 테이블의 크기
} IMAGE_DATA_DIRECTORY, *PIMAGE_DATA_DIRECTORY;
```

`DataDirectory` 배열에서 눈여겨볼 항목은 0번 **Export Directory**와 1번 **Import Directory**이며, 여기서는 1번을 따라간다.

## 2. 관련 구조체

### IMAGE_IMPORT_DESCRIPTOR

Import Directory는 `IMAGE_IMPORT_DESCRIPTOR` 구조체의 배열이다. 구조체 하나가 import하는 라이브러리 하나를 나타낸다.

```c
typedef struct _IMAGE_IMPORT_DESCRIPTOR {
    union {
        DWORD Characteristics;
        DWORD OriginalFirstThunk;  // +0x00  INT(Import Name Table)의 RVA
    };
    DWORD TimeDateStamp;           // +0x04
    DWORD ForwarderChain;          // +0x08
    DWORD Name;                    // +0x0C  라이브러리 이름 문자열의 RVA
    DWORD FirstThunk;              // +0x10  IAT(Import Address Table)의 RVA
} IMAGE_IMPORT_DESCRIPTOR;
```

일반적인 프로그램은 여러 라이브러리를 import하므로 라이브러리 개수만큼 배열로 존재하며, 배열의 끝은 NULL 구조체이다.

### IMAGE_THUNK_DATA

INT와 IAT는 둘 다 `IMAGE_THUNK_DATA` 구조체의 배열이고, NULL로 끝난다. 64비트에서는 항목 하나가 8바이트이다.

```c
typedef struct _IMAGE_THUNK_DATA64 {
    union {
        ULONGLONG ForwarderString;
        ULONGLONG Function;        // 함수 주소
        ULONGLONG Ordinal;         // Ordinal 값
        ULONGLONG AddressOfData;   // IMAGE_IMPORT_BY_NAME의 RVA
    } u1;
} IMAGE_THUNK_DATA64;
```

- `AddressOfData` : `IMAGE_IMPORT_BY_NAME` 구조체의 위치
- `Ordinal` : 최상위 비트가 1이면 이름 대신 Ordinal로 import한 것이다.

### IMAGE_IMPORT_BY_NAME

그럼 또 `IMAGE_IMPORT_BY_NAME`은 뭐냐.

```c
typedef struct _IMAGE_IMPORT_BY_NAME {
    WORD Hint;
    CHAR Name[1];   // 실제로는 NULL로 끝나는 가변 길이 문자열
} IMAGE_IMPORT_BY_NAME, *PIMAGE_IMPORT_BY_NAME;
```

- `Hint` : PE 로더가 함수를 빠르게 찾도록 돕는 값. 해당 DLL의 Export Name Pointer Table 인덱스이다. (정확하지 않아도 이름으로 다시 찾는다.)
- `Name` : import하려는 함수의 이름

## 3. PE 로더가 IAT를 채우는 순서

1. `IMAGE_IMPORT_DESCRIPTOR`의 `Name`을 읽어 라이브러리 이름을 얻는다.
2. 해당 라이브러리를 로딩한다. (`LoadLibrary("user32.dll")`에 해당)
3. `OriginalFirstThunk`를 읽어 INT의 주소를 얻는다.
4. INT의 항목을 하나 읽어 `IMAGE_IMPORT_BY_NAME`의 RVA를 얻는다.
5. `Hint` 또는 `Name`으로 함수의 시작 주소를 구한다. (`GetProcAddress`에 해당. Ordinal import라면 Ordinal 값을 사용한다.)
6. `FirstThunk`를 읽어 IAT의 주소를 얻는다.
7. INT와 같은 순번의 IAT 칸에 5에서 구한 함수 주소를 쓴다.
8. INT에서 NULL을 만날 때까지 4~7을 반복한다.
9. 다음 `IMAGE_IMPORT_DESCRIPTOR`로 넘어가 NULL 구조체를 만날 때까지 1~8을 반복한다.

## 4. 직접 따라가 보기

### 4-1. IMAGE_IMPORT_DESCRIPTOR 위치

Optional Header의 `DataDirectory`에서 Import Directory 값을 읽는다.

![IMAGE_DATA_DIRECTORY](./IAT-Image/1.png)

Import Directory의 RVA는 `0x16F14`이고, RAW로 바꾸면 `0x16314`이다. 이곳이 첫 번째 `IMAGE_IMPORT_DESCRIPTOR`의 위치이다.

### 4-2. Name → 라이브러리 이름

![IMAGE_IMPORT_DESCRIPTOR](./IAT-Image/2.png)

구조체의 `+0x0C`부터 4바이트가 `Name`이다. 값은 `0x171AE`이고, RAW로 바꾸면 `0x165AE`이다.

![USER32.dll](./IAT-Image/3.png)

`USER32.dll` 문자열이 확인된다.

### 4-3. OriginalFirstThunk → INT → 함수 이름

![IMAGE_IMPORT_DESCRIPTOR](./IAT-Image/2.png)

다시 돌아와서 `OriginalFirstThunk`의 값 `0x17190`을 RAW로 바꾸면 `0x16590`이다.

![INT](./IAT-Image/4.png)

INT의 첫 항목은 `0x171A0`으로, `IMAGE_IMPORT_BY_NAME`의 RVA이다. RAW로 바꾸면 `0x165A0`이다.

![IMAGE_IMPORT_BY_NAME](./IAT-Image/5.png)

`Hint`(`0x028B`) 뒤에 함수 이름 `MessageBoxW`가 있는 것을 확인할 수 있다.

### 4-4. FirstThunk → IAT → 함수 주소

IAT에는 로딩 후의 실제 함수 주소가 담기므로 동적 분석 환경에서 실행해 확인한다.

`FirstThunk`는 `Name` 바로 다음 멤버이며, 값은 `0xE240`이다.

![ImageBase](./IAT-Image/6.png)

`ImageBase + FirstThunk = 0x140000000 + 0xE240 = 0x14000E240`

![IAT](./IAT-Image/7.png)

해당 위치의 8바이트를 리틀 엔디언으로 읽으면 `0x00007FFF7053CB60`이다.

![MessageBoxW](./IAT-Image/8.png)

그 주소로 가면 `user32.dll`의 `MessageBoxW` 함수가 있다.

이렇게 PE 로더가 IAT를 채우는 과정을 따라와 봤다.

## 5. 정리: INT와 IAT의 차이

| 구분 | 가리키는 멤버 | 담고 있는 값 (메모리에 로딩된 후) |
|---|---|---|
| INT | `OriginalFirstThunk` | 어떤 함수가 필요한지 (함수 이름 정보의 RVA 또는 Ordinal) |
| IAT | `FirstThunk` | 실제 함수 주소 |

참고로 파일 상태의 IAT는 보통 INT와 같은 값을 담고 있다가, 로딩할 때 실제 함수 주소로 덮어써진다.
