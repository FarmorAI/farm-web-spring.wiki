## AWS S3 서비스 이해 및 연동 방법

### 1. AWS S3란?

AWS S3(Simple Storage Service)는 객체(Object) 기반의 스토리지 서비스로, 다양한 파일(이미지, 영상, 문서 등)을 클라우드 환경에서 저장하고 관리할 수 있습니다.

#### 주요 특징

- 무제한 용량의 객체 저장 가능
- RESTful API 기반으로 업로드 및 다운로드가 간편
- 높은 내구성과 보안성을 제공
- 전 세계 리전 분산 저장 지원
- 다양한 스토리지 클래스 제공 (Standard, IA, Glacier 등)

#### 주요 구성요소

- **버킷(Bucket)**: 객체를 저장하는 최상위 컨테이너이며, 글로벌하게 유일한 이름이 필요합니다.
- **객체(Object)**: 파일 데이터와 메타데이터로 구성된 개별 파일이며, 버킷 내 고유 키(Key)를 가집니다.
- **IAM(Identity and Access Management)**: S3 자원에 대한 접근 권한 설정을 관리하는 서비스

### 2. AWS S3 파일 업로드 동작 방식

#### 프로세스 흐름

1. **React(프론트엔드)**

   - 사용자가 파일을 선택하여 FormData 형태로 Spring Boot 서버로 전송

2. **Spring Boot(백엔드)**

   - MultipartFile 형태로 파일 데이터를 처리하여 AWS S3에 스트림 방식으로 업로드

3. **AWS S3(저장소)**

   - 스트림으로 전송된 파일을 버킷 내에 저장하고, 저장된 파일의 접근 URL을 반환

4. **응답 처리**

   - 파일 URL을 React에 전달하여 데이터베이스에 저장하거나 클라이언트 화면에 미리보기 제공

### 3. Spring Boot를 통한 AWS S3 연동

#### 의존성 추가(Gradle)

```gradle
implementation 'software.amazon.awssdk:s3:2.20.0'
implementation 'software.amazon.awssdk:auth:2.20.0'
```

#### application.yml 설정

```yml
servlet:
  multipart:
    enabled: true
    max-file-size: 50MB
    max-request-size: 50MB

cloud:
  aws:
    credentials:
      access-key: ${AWS_ACCESS_KEY}
      secret-key: ${AWS_SECRET_KEY}
    region:
      static: ap-northeast-2
    s3:
      bucket: ${AWS_S3_BUCKET}
```

#### AWS S3 클라이언트 설정 (S3Config.java)

```java
@Configuration
public class S3Config {

    @Value("${cloud.aws.region.static}")
    private String region;

    @Value("${cloud.aws.credentials.access-key}")
    private String accessKey;

    @Value("${cloud.aws.credentials.secret-key}")
    private String secretKey;

    @Bean
    public S3Client s3Client() {
        return S3Client.builder()
                .region(Region.of(region))
                .credentialsProvider(StaticCredentialsProvider.create(
                        AwsBasicCredentials.create(accessKey, secretKey)))
                .build();
    }
}
```

#### AWS S3 파일 업로드 서비스 (S3Service.java)

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class S3Service {

    @Value("${cloud.aws.s3.bucket}")
    private String bucket;

    @Value("${cloud.aws.region.static}")
    private String region;

    private final S3Client s3Client;

    public String uploadFile(MultipartFile file) {
        String fileName = UUID.randomUUID() + "_" + file.getOriginalFilename();
        try {
            s3Client.putObject(
                PutObjectRequest.builder().bucket(bucket).key(fileName).build(),
                RequestBody.fromBytes(file.getBytes()));
            return getPublicUrl(fileName);
        } catch (Exception e) {
            throw new RuntimeException("파일 업로드 중 오류 발생", e);
        }
    }

    private String getPublicUrl(String fileName) {
        return String.format("https://%s.s3.%s.amazonaws.com/%s", bucket, region, fileName);
    }
}
```

### 4. React 클라이언트에서의 파일 업로드

#### 업로드 프로세스

- 사용자가 상품 정보 입력 및 이미지 업로드
- FormData를 활용해 JSON 형식의 상품 정보와 이미지 파일을 함께 전송
- JWT 토큰을 포함하여 인증된 API 요청 수행

#### 주요 코드 예시

```javascript
const handleSubmit = async (e) => {
    e.preventDefault();

    const productData = {
        name: formData.name,
        variety: formData.variety,
        price: formData.price,
        stock: formData.stock,
        description: formData.description,
    };

    const data = new FormData();
    data.append("product", new Blob([JSON.stringify(productData)], { type: "application/json" }));
    data.append("file", formData.imageUrl);

    try {
        const res = await axios.post(`${API_BASE_URL}/product`, data, {
            headers: {
                "Authorization": `Bearer ${getCookie("jwt")}`,
                "Content-Type": "multipart/form-data",
            },
        });
        alert("상품이 성공적으로 등록되었습니다.");
    } catch (error) {
        alert("상품 등록에 실패했습니다.");
    }
};
```

### 5. 시퀀스 다이어그램

MultipartFile 업로드 방식

![image](https://github.com/user-attachments/assets/35b00c9e-2dfd-4bc9-801f-57eb843b4f32)

MultipartFile 업로드는 Spring Boot에서는 MultipartFile 인터페이스를 이용하여 클라이언트가 업로드한 파일을 처리할 수 있습니다.
이 방식은 파일을 서버에서 직접 저장하거나, AWS S3 같은 외부 스토리지에 업로드할 때 사용됩니다.

1.	React (프론트엔드)
•	사용자가 파일을 선택하고 첨부 파일을 FormData로 변환하여 Spring Boot 서버로 전송.

2.	Spring Boot (백엔드)
•	React에서 받은 파일 데이터를 MultipartFile 객체로 변환.
•	MultipartFile을 사용하여 AWS S3에 스트림 데이터로 업로드.

3.	AWS S3 (저장소)
•	Spring Boot에서 받은 스트림 데이터를 S3 버킷에 저장.
•	업로드 완료 후 S3 파일 URL을 반환.

4.	응답 처리
•	S3에서 반환된 파일 URL을 React에 응답.
•	React는 해당 URL을 데이터베이스에 저장하거나 미리보기 이미지로 표시.



### 6. 추가 고려사항

- 파일 업로드 시 S3 접근 권한 설정 (IAM 정책)
- 업로드된 파일의 라이프사이클 관리 (버전 관리 및 자동 삭제 설정)
- 업로드 및 다운로드 성능 최적화 (CloudFront를 활용한 CDN 구성)

