# 자바의 입출력
## 바이트 기반(InputStream, OutStream) vs 문자 기반(Reader, Writer)
자바에서 입출력 클래스는 바이트 기반과 문자 기반 클래스로 나눠진다.  
바이트 기반은 데이터르 1byte씩 읽고 문자 기반은 2byte씩 읽는다.  
잘 알다시피 자바는 기본 문자 단위가 2byte이므로 문자 데이터를 전송할 때는 문자 기반 클래스인 Reader와 Wirter를 사용하는게 용의하다.

### 바이트기반 스트림 - InputStream, OutputStream
InputStream과 OutputStream은 모든 바이트기반의 스트림의 조상이며 추상 클래스이다.  
<br/>
|입력스트림|출력스트림|입출력 대상의 종류|
|------|---|---|
|FileInputStream|FileOutputStream|파일|
|ByteArrayInputStream|ByteArrayOutputStream|메모리(byte 배열)|
|PipedInputStream|PipedOutputStream|프로세스 (프로세스간의 통신)|
|AudioInputStream|AudioOutputStream|오디오장치|
> 이들은 모두 InputStream, OutputStream의 자손들이다.

<br/>
<br/>

### 문자기반 스트림 - Reader, Writer
자바는 C언어와 달리 한 문자를 의미하는 char형이 2byte이기 때문에 바이트기반 스트림으로는 문자를 처리하는데 어려움이 있다.  
이 점을 보완하기 위해 문자기반의 스트림이 제공된다.
<br/>
|입력스트림|출력스트림|입출력 대상의 종류|
|------|---|---|
|FileReader|FileWriter|파일|
|CharArrayReader|CharArrayWriter|메모리(byte 배열)|
|PipedReader|PipedWriter|프로세스 (프로세스간의 통신)|
|AudioReader|AudioWriter|오디오장치|
|StringReader|StringWriter|문자열|
> StringBufferInputStream, StringBufferOutputStream은 StringReader와 StringWriter로 대체되어 더 이상 사용 X

<br/>
<br/>

### 보조 스트림
스트림의 기능을 보완하기 위해 보조 스트림이란게 제공된다.  
이 보조스트림은 실제 데이터를 옮길 수 있는 기능은 없다.  
하지만 스트림의 기능을 향상시키거나 새로운 기능을 추가할 수 있다.
데코레이터 패턴을 생각하면 이해하기 편하고 실제로 데코레이터 패턴으로 구현하였다.

```
// 먼저 기반스트림 생성
FileInputStream fis = new FileInputStream("test.txt");

// 기반스트림을 이용해서 보조스트림을 생성한다.
BufferedInputStream bis = new BufferedInputStream(fis);
```
<br/>

|입력|출력|설명|
|------|---|---|
|FilterInputStream|FilterOutputStream|필터를 이용한 입출력 처리|
|BufferedInputStream|BufferedOutputStream|버퍼를 이용한 입출력 성능향상|
|DataInputStream|DataOutputStream|int, float와 같은 기본형 단위로 데이터를 처리하는 기능|
|SequenceInputStream|없음|두 개의 스트림을 하나로 연결|
|LineNumberInputStream|없음|읽어 온 데이터의 라인 번호를 카운트(JDK1.1부터 LineNumberReader로 대체)|
|ObjectInputStream|ObjectOutputStream|데이터를 객체단위로 읽고 쓰는데 사용. 주로 파일을 이용하며 객체 직렬화와 관련있음|
|없음|PrintStream|버퍼를 이용하며, 추가적이니 print 관련 기능(print, printf, println)|
|PushbackInputStream|없음|버퍼를 이용해서 읽어 온 데이터를 다시 되돌리는 기능(unread, push back to buffer)|