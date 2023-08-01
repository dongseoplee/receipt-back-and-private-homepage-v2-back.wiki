Welcome to the private-homepage-v2-back wiki!

### 2023-07-31
* 문제점: AWS Target Group에서 80번 포트 Unhealthy 이슈 발생 
* 원인: GetMapping("/") 선언하지 않아 404 오류 (Whitelabel 페이지)
* 해결 방법: GetMapping("/") 선언 -> 80번 포트 Healthy