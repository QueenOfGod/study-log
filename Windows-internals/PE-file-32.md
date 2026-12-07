# PE File Format (32bit)

> PE(Portable Executable) 파일의 구조를 헤더 순서대로 정리한 노트

## 목차

1. [VA & RVA](#1-va--rva)
2. [PE Header 구조 한눈에 보기](#2-pe-header-구조-한눈에-보기)
3. [DOS Header](#3-dos-header)
4. [NT Header](#4-nt-header)
   - [Signature](#41-signature)
   - [IMAGE_FILE_HEADER](#42-image_file_header)
   - [IMAGE_OPTIONAL_HEADER32](#43-image_optional_header32)
5. [IMAGE_SECTION_HEADER](#5-image_section_header)
6. [섹션별 용도](#6-섹션별-용도)

---

## 1. VA & RVA

| 용어 | 풀네임 | 의미 |
|------|--------|------|
| **VA** | Virtual Address | 프로세스 가상 메모리의 **절대 주소** |
| **RVA** | Relative Virtual Address | 기준 위치(ImageBase)로부터의 **상대 주소** |

```
RVA + ImageBase = VA
```

### 왜 RVA를 쓸까?

- PE 헤더 내의 정보는 **RVA 형태**인 것이 많다.
- PE 파일이 로드될 가상 메모리 위치에 이미 다른 PE 파일(DLL)이 올라와 있을 수 있다.
- 이 경우 **재배치(Relocation)** 과정을 거쳐 다른 위치에 로딩해야 한다.
- 헤더 정보가 VA(절대 주소)였다면 재배치 후 정상적인 접근이 불가능하다.
- RVA는 기준 위치에 대한 상대 주소라서 **재배치가 일어나도 값이 변하지 않으므로** 문제없이 원하는 정보에 접근할 수 있다.

---

## 2. PE Header 구조 한눈에 보기

```
┌─────────────────────────┐
│ DOS Header              │  ← e_magic("MZ"), e_lfanew
├─────────────────────────┤
│ DOS Stub (옵션)          │
├─────────────────────────┤
│ NT Header               │  ← e_lfanew가 가리키는 위치
│  ├ Signature ("PE")     │
│  ├ IMAGE_FILE_HEADER    │
│  └ IMAGE_OPTIONAL_HEADER│
├─────────────────────────┤
│ Section Header들        │
├─────────────────────────┤
│ .text / .rdata / .data  │
│ .rsrc / .reloc ...      │  ← 실제 섹션 데이터
└─────────────────────────┘
```

![PE Format](./PE-file-32-image/PE_FORMAT_view.jpg)

---

## 3. DOS Header

```c
typedef struct _IMAGE_DOS_HEADER {
    WORD   e_magic;      // DOS signature : 4D5A ("MZ")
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
    LONG   e_lfanew;     // offset to NT header
} IMAGE_DOS_HEADER, *PIMAGE_DOS_HEADER;
```

### 중요 멤버

| 멤버 | 설명 |
|------|------|
| `e_magic` | DOS signature. `4D5A` = **"MZ"**. exe, pdf 등 파일 종류마다 signature가 다르다. |
| `e_lfanew` | **NT Header의 위치(오프셋)**. 이 값이 가리키는 곳에 `IMAGE_NT_HEADERS` 구조체가 반드시 존재해야 한다. |

> **참고** — DOS Stub의 존재 여부는 옵션이며 크기도 일정하지 않다. DOS Stub이 없어도 파일 실행에는 문제가 없다.

---

## 4. NT Header

```c
typedef struct _IMAGE_NT_HEADERS {
    DWORD                   Signature;
    IMAGE_FILE_HEADER       FileHeader;
    IMAGE_OPTIONAL_HEADER32 OptionalHeader; // 64비트에서는 IMAGE_OPTIONAL_HEADER64
} IMAGE_NT_HEADERS32, *PIMAGE_NT_HEADERS32;
```

### 4.1 Signature

- 첫 번째 멤버. 값은 `5045` = **"PE"**

### 4.2 IMAGE_FILE_HEADER

```c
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

#### 중요 멤버 4개

> 정확히 세팅되어 있지 않으면 파일이 정상 실행되지 않는다.

| # | 멤버 | 설명 |
|---|------|------|
| 1 | `Machine` | 실행될 CPU 아키텍처. 아키텍처마다 고유한 값을 갖도록 정의되어 있다. |
| 2 | `NumberOfSections` | PE 파일 내 존재하는 섹션 개수 (x86, x64에 따라 달라지는 점이 있음) |
| 3 | `SizeOfOptionalHeader` | `IMAGE_OPTIONAL_HEADER`(32/64) 구조체의 크기. x86/x64 간 구조체가 조금씩 다르다. |
| 4 | `Characteristics` | 파일의 속성. 여러 정보를 **bit OR** 형식으로 나타낸다. |

그 외: `TimeDateStamp`는 **빌드 시간**을 나타내는 값이다.

### 4.3 IMAGE_OPTIONAL_HEADER32

```c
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

#### 중요 멤버

| # | 멤버 | 설명 |
|---|------|------|
| 1 | `Magic` | **PE32는 `0x10B`, PE32+(64bit)는 `0x20B`**. 이 값을 보고 이후 멤버의 해석 방식이 결정된다. |
| 2 | `AddressOfEntryPoint` | **EP(Entry Point)의 RVA**. `.text` 섹션의 시작 RVA일 수도 있지만 아닐 수도 있다. 처음 실행되는 위치를 의미할 뿐이다. |
| 3 | `ImageBase` | 윈도우 로더가 PE를 메모리에 로드할 때의 **가상 주소 공간 시작 주소**. 링커가 써두는 값이며, ASLR이 꺼져 있다면 가능한 한 이 주소에 그대로 적재된다. |
| 4 | `SectionAlignment` / `FileAlignment` | 아래 별도 설명 참고 |
| 5 | `SizeOfImage` | PE 파일이 메모리에 로딩되었을 때 가상 메모리에서 **PE Image가 차지하는 전체 크기** |
| 6 | `SizeOfHeaders` | **PE 헤더 전체 크기**. `FileAlignment`의 배수여야 하며, 첫 섹션의 RAW 데이터 시작 위치와 일관성이 있어야 한다. |
| 7 | `Subsystem` | 윈도우 로더가 이 값을 읽어 해당 프로세스를 어느 서브시스템과 연계할지 결정한다. (GUI라면 윈도우 메시지 큐 등을 제공) |
| 8 | `NumberOfRvaAndSizes` | `IMAGE_DATA_DIRECTORY` 배열의 요소 개수. 일반적으로 `0x10`으로 고정. |
| 9 | `DataDirectory` | `IMAGE_DATA_DIRECTORY` 구조체 배열. 인덱스 `0 ~ 0xF`가 있으며 각 항목마다 정의된 값을 가진다. 그중 **0 / 1 / 2 / 9**가 특히 중요하다. |

#### SectionAlignment / FileAlignment

| 멤버 | 기준 | 의미 |
|------|------|------|
| `FileAlignment` | **파일** | 파일에서 섹션의 최소 단위 |
| `SectionAlignment` | **메모리** | 메모리에서 섹션의 최소 단위 |

- 섹션마다 권한(R/W/X)을 다르게 설정해 **개별 페이지로 보호**할 수 있다.
- 파일 / 메모리상의 섹션 크기는 반드시 각각 `FileAlignment` / `SectionAlignment`의 **배수**여야 한다.

#### 추후 정리할 멤버

- [ ] `BaseOfCode`
- [ ] `BaseOfData`
- [ ] `MajorSubsystemVersion`
- [ ] `DllCharacteristics`

---

## 5. IMAGE_SECTION_HEADER

```c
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

### 중요 멤버

| # | 멤버 | 설명 |
|---|------|------|
| 1 | `VirtualSize` | 섹션이 메모리에 올라갔을 때 실제로 점유할 수 있는 바이트 수 |
| 2 | `VirtualAddress` | 메모리에서 섹션의 시작 주소 (`SectionAlignment`의 배수여야 함) |
| 3 | `SizeOfRawData` | 파일에서 섹션이 차지하는 크기 |
| 4 | `PointerToRawData` | 파일에서 섹션의 시작 위치 |
| 5 | `Characteristics` | 섹션의 속성 (bit OR) |

> **주의** — 중요 멤버의 값이 이상한 값으로 변경되면 파일은 실행되지 않는다.

---

## 6. 섹션별 용도

| 섹션 | 용도 |
|------|------|
| `.text` | CPU가 실행할 **기계어 코드**가 담긴 영역 |
| `.rdata` | 변경되지 않는 상수, 테이블 등 **읽기 전용 데이터** 영역 |
| `.data` | **초기값이 있는 전역 / 정적 변수**가 저장되는 영역 |
| `.rsrc` | 아이콘, 비트맵, 대화상자 등 **프로그램 리소스**가 트리 구조로 저장된 영역 |
| `.reloc` | 실제 로드 주소가 바뀔 때 절대 주소를 한꺼번에 고쳐주는 **재배치 정보** 테이블 |

---

**참조** : <https://kj0on.tistory.com/21#3-3._IMAGE_NT_HEADERS>
