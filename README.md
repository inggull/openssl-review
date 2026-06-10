# OpenSSL 사용법

## 파일 출력 옵션

파일 자체의 PEM/DER 블록을 제외하고 출력: -noout\
전체 내용을 텍스트 형식으로 상세히 출력: -text

## 개인키 생성

RSA 전용 방식(호환성을 중시): `openssl genrsa -out privkey.pem <rsa_keygen_bits>`\
ECC 전용 방식(보안성을 중시): `openssl ecparam -name <ecctype> -out privkey.pem`\
ECC 타입 목록 보기: `openssl ecparam -list_curves`\
현대적인 방식(두 방식을 통합): `openssl genpkey -algorithm <RSA/EC> -pkeyopt <type>:<value> -out privkey.pem`\
암호화 설정 타입: `-aes128`, `-aes256`, `-3des`\
암호 설정 시 비밀번호 입력 건너뛰기 옵션 (genrsa만 가능): `-passout pass:<password>`

### 2048비트 RSA 개인키 생성 (비밀번호 없음)

`openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out privkey.pem`\
`openssl genrsa -out privkey.pem 2048`

### EC(P-256) 개인키 생성 (비밀번호 없음)

`openssl ecparam -name P-256 -out privkey.pem`

### AES-256으로 암호화된 EC(P-256) 개인키 생성

`openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out privkey.pem -aes256`

## 개인키 설정

개인키 보기: `openssl <rsa/ec> -in privkey.pem`\
개인키 일관성 검증: `openssl pkey -check -in privkey.pem`\
비밀번호 입력 건너뛰기 옵션: `-passin pass:<password>`\
암호를 제거한 개인키를 생성: `openssl <rsa/ec> -in privkey.pem -out privkey.pem`\
공개키 생성: `openssl <rsa/ec> -pubout -in privkey.pem -out pubkey.pem`\
개인키와 공개키는 같은 `modulus`를 갖는다

## 해싱 값 서명 및 검증 과정

서명 생성: 원본 파일의 해싱 값을 개인키(privkey.pem)로 서명하여 서명 파일(signature.bin)을 생성\
서명 검증: 공개키로 서명 파일을 복호화해서 얻은 원본 파일의 해싱 값이 검증할 파일의 해싱 값과 일치하는지 확인

1. SHA-256(기본 옵션)으로 파일에서 해싱 값 추출: `openssl dgst -sha256 "<filepath>"`
2. SHA-256(기본 옵션)으로 서명 생성: `openssl dgst -sha256 -sign privkey.pem -out signature.bin "<filepath>"`
3. SHA-256(기본 옵션)으로 서명 검증: `openssl dgst -sha256 -verify pubkey.pem -signature signature.bin "<filepath>"`

## 인증서

### 인증 요청서 항목

* Country Name(C): ISO 형식의 두 글자 국가 코드, 기본 값은 `AU`
* State or Province Name(ST): 업체가 위치한 주/도/시 전체 이름, 기본 값은 `Some-State`
* Locality Name(L): 업체가 위치한 시/군/구
* Organization(O): 사업자 등록증에 등록되어있는 영문 회사명, 기본 값은 `Internet Widgits Pty Ltd`
* Organization Unit(OU): 부서명
* Common Name(CN): 웹 브라우저나 클라이언트가 접속하는 URL의 호스트명과 같은지 확인하는 도메인 주소로, SSL/TLS 연결의 유효성을 검증하는 가장 중요한 항목

### 인증 요청서

인증서 요청서 생성: `openssl req -new -key privkey.pem -out csr.pem`\
인증서 요청서를 건너뛰고 바고 인증서를 생성하는 옵션: `-x509`\
인증서 요청서 항목을 작성하는 옵션: `-subj "/C=KR/ST=Seoul/O=company/CN=example.com"`\
인증서 요청서에 추가 항목을 전달하는 옵션: `-addext "basicConstraints = critical, CA:true, pathlen:0"`\
인증서 요청서 생성시 개인키 암호를 제거하는 옵션: `-nodes`\
인증서 요청서 보기: `openssl req -in csr.pem`

### SHA-256(기본 옵션)으로 해싱된 유효 기간(기본은 30일) 1년의 인증서(x509 표준 문서)를 발급

`openssl x509 -req -in csr.pem -out cert.pem -sha256 -days 365`

자동으로 시리얼 번호를 할당하여 관리하는 옵션: `-CAcreateserial`\
인증서 생성에서는 `-addext` 옵션을 사용할 수 없기 때문에 인증서의 확장 필드를 설정하기 위해 `-extfile`과 `-extensions` 옵션을 사용해서 사용자 지정 확장 설정 파일을 직접 전달해야 한다\
인증서 보기: `openssl x509 -in cert.pem`\
인증서는 `-CAfile`로 Root CA까지 포함된 CA 권한이 있는 인증서를 전부 포함해야 검증이 가능\
인증서 검증: `openssl verify -CAfile root.pem chain.pem`, `openssl verify -CAfile root.pem fullchain.pem`

## Chains of Trust

![Chains of Trust](chains_of_trust.png "Chains of Trust")

Root CA 인증서 -> Intermediate CA 인증서 -> End-entity 인증서\
e.g. ISRG Root X1(Internet Security Research Group) -> R11(Let's Encrypt) -> example.com\
웹에서는 최소 2개부터 많으면 20개까지 인증서가 신뢰 사슬로 연결되어 있다

### 검증 과정

#### 하위 인증서 생성

상위 인증서의 개인키로 상위 인증서의 해싱 값을 서명하고 서명자 정보와 서명을 하위 인증서에 전달

#### 하위 인증서 검증

1. End-entity 인증서로부터 서명자 정보를 통해 브라우저가 신뢰하는 인증서인 Root CA 인증서까지 도달
2. Root CA 인증서의 공개키로 Intermediate CA 인증서의 서명을 복호화 한 후 Root CA 인증서의 해싱 값과 일치하는지 검증
3. 이 검증 과정을 Root CA 인증서부터 End-entity 인증서까지 진행

## Self-signed Chains of Trust

### 파일 명명

* `privkey.pem`: 서버의 개인키
* `cert.pem`: 서버의 공개키와 상위 인증서의 서명이 포함된 인증서
* `chainkey.pem`: 상위 인증서의 개인키
* `chain.pem`: 상위 인증서로부터 인증 받은 하위 인증서로, 다른 하위 인증서를 서명하려면 자신도 CA 자격을 보유해야 한다
* `fullchain.pem`: 웹 클라이언트에는 Intermediate 인증서가 없을 수도 있기 때문에 서버의 End-entity 인증서와 Intermediate 인증서 둘 다 서버에 등록해야 하기 때문에 `cert.pem` 인증서 뒤에 `chain.pem` 인증서를 이어준 인증서 묶음 파일을 사용할 수 있다
* `rootkey.pem`: Root CA의 개인키
* `root.pem`: 자신의 공개키와 자체 서명이 포함된 Root CA의 인증서

### Root CA 인증서

1. 개인키 생성: `openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out rootkey.pem -aes256`
2. Self-Signed 인증서 발급 : `openssl req -x509 -new -key rootkey.pem -out root.pem -sha512 -days 365 -subj "/C=KR/ST=Seoul/O=Root"`

### Intermediate CA 인증서

1. 개인키 생성: `openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out chainkey.pem -aes256`
2. 요청서 생성: `openssl req -new -key chainkey.pem -out chaincsr.pem -sha512 -subj "/C=KR/ST=Seoul/O=Intermediate"`
3. 인증서 발급: `openssl x509 -req -in chaincsr.pem -CA root.pem -CAkey rootkey.pem -out chain.pem -sha512 -days 365`

인증서 요청서에 확장 정보를 전달하였더라도 인증서를 발급할 때 입력한 확장 정보 대로 인증서에 반영된다\
인증서 발급 후 `X509v3 extensions` 부분에서 `X509v3 Basic Constraints: CA:TRUE`으로 세팅되어 있는지 확인\
Intermediate 인증서의 `X509v3 extensions` 부분에서 `X509v3 Basic Constraints: CA:FALSE`로 세팅이 되어 있다면\
인증서 검증 시 `invalid CA certificate` 오류로 하위 인증서를 검증해줄 수 없으므로\
인증서 발급에서 `-extfile openssl.conf -extensions x509v3` 옵션을 추가하여 확장 설정 파일을 불러와야 한다

#### X509v3 Basic Constraints 확장 필드 값

* `critical`: 확장을 중요로 표시하여 인증서 유효성 검사 소프트웨어가 기본 제약 조건 확장을 이해하지 못하면 인증서를 거부해야 한다
* `CA:TURE`: CA로서 하위 인증서를 검증하도록 허용
* `pathlen:n`: `CA:TURE`일 경우 인증서 체인에서 이 CA 인증서 아래에 존재할 수 있는 중간 CA 인증서의 최대 개수를 n개로 제한할 수 있으며, 만약 값이 0이라면 이 인증서는 End-entity 인증서만 서명할 수 있다

#### Intermediate CA 인증서 검증

`root.pem` 인증서로 `chain.pem` 인증서를 검증

### End-entity 인증서

1. 개인키 생성: `openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out privkey.pem -aes256`
2. 요청서 생성 : `openssl req -new -key privkey.pem -out csr.pem -sha512 -subj "/C=KR/ST=Seoul/O=End-entity/CN=example.com"`
3. 인증서 발급 : `openssl x509 -req -in csr.pem -CA chain.pem -CAkey chainkey.pem -out cert.pem -sha512 -days 365`

#### End-entity 인증서 검증

`root.pem` 인증서로 `cert.pem` 인증서 뒤에 `chain.pem` 인증서를 이어준 인증서 묶음 파일인 `fullchain.pem` 인증서를 검증

## 리눅스 방화벽 기본 설정

데비안(Debian)은 기본 설치 시 활성화된 방화벽 소프트웨어가 없으며, 모든 포트와 연결이 열려 있는 상태가 기본 값이다\
방화벽 설치: `sudo apt install ufw`\
수신 차단: `sudo ufw default deny incoming`\
발신 허용: `sudo ufw default allow outgoing`\
방화벽 활성화: `sudo ufw enable`

## 리눅스에서 443 포트 사용하기

### ufw(uncomplicated firewall)

방화벽 활성화: `sudo ufw enable`\
HTTPS 서비스 이름으로 허용: `sudo ufw allow https`\
포트 번호로 직접 허용: `sudo ufw allow 443/tcp`\
설정 적용: `sudo ufw reload`\
설정 확인: `sudo ufw status verbose`\
규칙 삭제: `sudo ufw delete allow 443/tcp`

### firewalld

포트 추가: `sudo firewall-cmd --zone=public --add-port=443/tcp --permanent`\
설정 적용: `sudo firewall-cmd --reload`\
설정 확인: `sudo firewall-cmd --zone=public --list-all`

### iptables

포트 허용: `sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT`\
출력 허용: `sudo iptables -A OUTPUT -p tcp --dport 443 -j ACCEPT`
