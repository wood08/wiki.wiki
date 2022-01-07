1. 설치된 Java 버전 확인하기
```
$ /usr/libexec/java_home -V
Matching Java Virtual Machines (2):
    16.0.1, x86_64:	"AdoptOpenJDK 16"	/Library/Java/JavaVirtualMachines/adoptopenjdk-16.jdk/Contents/Home
    11.0.11, x86_64:	"AdoptOpenJDK 11"	/Library/Java/JavaVirtualMachines/adoptopenjdk-11.jdk/Contents/Home

/Library/Java/JavaVirtualMachines/adoptopenjdk-16.jdk/Contents/Home
```

2. 현재 기본 실행되는 Java 버전 확인하기
```
$ java -version
openjdk version "16.0.1" 2021-04-20
OpenJDK Runtime Environment AdoptOpenJDK-16.0.1+9 (build 16.0.1+9)
OpenJDK 64-Bit Server VM AdoptOpenJDK-16.0.1+9 (build 16.0.1+9, mixed mode, sharing)
```

3. PATH 설정하기(zsh 기준)
```
$ vi ~/.zshrc

// 다음 내용 추가
# Java PATH
# Java 11
export JAVA_HOME=$(/usr/libexec/java_home -v 11)
export PATH=${PATH}:$JAVA_HOME/bin:

# Java 16
# export JAVA_HOME=$(/usr/libexec/java_home -v 16)
# export PATH=${PATH}:$JAVA_HOME/bin:
```

4. PATH 변경 적용
```
# source ~/.zshrc
```