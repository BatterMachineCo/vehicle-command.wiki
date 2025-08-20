## 별도 레포 판 이유
* 쿠버네티스 자동 배포 연동하기 위함.
* 새로운 배포 추가시 workflow 파일만 추가하면 되므로 배포가 간단함

## 배포 현황
* Global : vehicle-command.drev.ai 
* China : vehicle-command.drev.asia
* Test  : vehicle-command.drev.kr (test용 cluster에 별도 배포)


## Requirement
* Azure Kubernetes Cluster (배포할 쿠버네티스 클러스터)
* Azure Container Registry (컨테이너 이미지 저장소)
* 동일 도메인으로 배포된 API, Telemetry 서비스
* 해당 도메인 SSL 인증서 (tls.crt, tls.key)
  * 인증서 발급 후 Kubernetes Secret에 등록 필요
  * [발급 업데이트 방법](https://github.com/BatterMachineCo/drev-k8s-system/wiki/9.-Secret-관리-(SSL,-Key))


## 배포 방법
* 기존 workflow 재사용 
  * Vehicle Command Repo (https://github.com/BatterMachineCo/vehicle-command)에서 .github/workflows 실행
<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/35c9e126-c029-4fce-8b44-9a2296890f78" />

* 기존 클러스터에 배포를 추가할 경우
  * 기존 workflow 파일 복사해서 새로 추가. - DEPLOYMENT_MANIFEST_PATH, NAMESPACE만 배포하려는 매니페스트, 네임스페이스 맞춰서 수정
```
on:
  push:
    branches: [main]
  workflow_dispatch:

env:
  ACR_RESOURCE_GROUP: drev-kube-kr
  AZURE_CONTAINER_REGISTRY: drevkubeacr
  CONTAINER_NAME: vehicle-command-proxy
  CLUSTER_NAME: drev-kube-kr
  CLUSTER_RESOURCE_GROUP: drev-kube-kr
  CLUSTER_RESOURCE_TYPE: Microsoft.ContainerService/managedClusters
  DEPLOYMENT_MANIFEST_PATH: ./manifests/china
  DOCKER_FILE: ./Dockerfile
  BUILD_CONTEXT_PATH: ./
  NAMESPACE: drev-china
  ENABLENAMESPACECREATION: false
  AUTH_TYPE: SERVICE_PRINCIPAL
```

