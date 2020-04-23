입력 파일에 대하여 CRC32(normal과 MPEG2) 값을 얻는 것이 필요해서, 간단히 구현해 보았다.  
단, 최적화는 전혀 되어 있지 않기 때문에 큰 파일인 경우는 시간이 오래 걸릴 수 있다.  
Windows와 Linux에서 빌드하여 사용할 수 있다. (아래는 Linux에서의 빌드 및 실행 예)
```bash
$ make
$ ./crc32 <input_file_name>
CRC32: 0xXXXXXXXX
CRC32_MPEG2: 0xYYYYYYYY
```
