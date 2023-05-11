# filestat1
`
void filestat1(void);
`

-함수 설명 : 전역 변수로 설정된 struct stat type의 stat1에, "text1" 파일의 정보를 불러옵니다.

-매개변수 : void

-리턴 값 : void

# filestat2
`
void filestat2(void);
`

-함수 설명 : 전역 변수로 설정된 struct stat type의 stat2에, "text2" 파일의 정보를 불러옵니다.

-매개변수 : void

-리턴 값 : void


# filetime1
`
void filetime1(void);
`

-함수 설명 : 전역 변수로 설정된 struct tm* type의 time1에 메모리 동적 할당을 한 뒤,  stat1의 시간 정보(st_mtime)을 불러옵니다. 이 함수를 사용 하기 전에 반드시 filestat1 함수를 먼저 사용 하여, stat1 변수에 "text1"의 정보를 불러와야 합니다. 그렇지 않을 경우 예기치 않은 결과가 나타 날 수 있습니다.

-매개변수 : void

-리턴 값 : void

# filetime2
`
void filetime2(void);
`

-함수 설명 : 전역 변수로 설정된 struct tm* type의 time2에 메모리 동적 할당을 한 뒤,  stat2의 시간 정보(st_mtime)을 불러옵니다. 이 함수를 사용 하기 전에 반드시 filestat2 함수를 먼저 사용 하여, stat2 변수에 "text2"의 정보를 불러와야 합니다. 그렇지 않을 경우 예기치 않은 결과가 나타 날 수 있습니다.

-매개변수 : void

-리턴 값 : void

# sizecmp
`
void sizecmp(void);
`

-함수 설명 : 전역으로 설정된 struct stat type의 stat1, stat2 를 이용하여, "text1", "text2" 간의 파일 크기를 비교합니다. 비교한 결과는 콘솔 창을 통해 출력 됩니다. 이 함수를 사용 하기 전 반드시 filestat1, filestat2 함수를 먼저 사용하여, stat1, stat2변수에 파일의 정보를 불러와야 하며, 그렇지 않을 경우 예기치 않은 결과가 나타날 수 있습니다.

-매개변수 : void

-리턴 값 : void

# blockcmp
`
void blockcmp(void);
`

-함수 설명 : 전역으로 설정된 struct stat type의 stat1, stat2 를 이용하여, "text1", "text2" 간의 파일 블럭 크기를 비교합니다. 비교한 결과는 콘솔창을 통해 출력 됩니다. 이 함수를 사용 하기 전 반드시 filestat1, filestat2 함수를 먼저 사용하여, stat1, stat2변수에 파일의 정보를 불러와야 하며, 그렇지 않을 경우 예기치 않은 결과가 나타날 수 있습니다.

-매개변수 : void

-리턴 값 : void

# datecmp
`
void datecmp(void);
`

-함수 설명 : 전역으로 설정된 struct tm* type의 time1, time2를 이용하여, "text1", "text2" 간의 최종 파일 수정 날짜를 비교합니다. 이 때 날짜는 년, 월 을 기준으로 비교 됩니다. 비교 결과는 콘솔 창을 통해 출력 됩니다. 이 함수를 사용 하기 전 반드시 filetime1, filetime2 함수를 먼저 사용하여, time1, time2 변수에 파일의 시간 정보를 불러와야 하며, 그렇지 않을 경우 예기치 않은 결과가 나타날 수 있습니다.

-매개변수 : void

-리턴 값 : void

# timecmp
`
void timecmp(void);
`

-함수 설명 : 전역으로 설정된 struct tm* type의 time1, time2를 이용하여, "text1", "text2" 간의 최종 파일 수정 시간을 비교합니다. 비교 결과는 콘솔 창을 통해 출력 됩니다. 이 함수를 사용 하기 전 반드시 filetime1, filetime2 함수를 먼저 사용하여, time1, time2 변수에 파일의 시간 정보를 불러와야 하며, 그렇지 않을 경우 예기치 않은 결과가 나타날 수 있습니다.

-매개변수 : void

-리턴 값 : void
