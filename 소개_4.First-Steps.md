# **첫 번째 단계**

*첫 번째 단계* 가이드는 초기 설치 후 orcharhino 구성에 대한 제안을 제공합니다.

- 사용자 메뉴에서 계정 설정을 구성하고 로그아웃할 수 있습니다.
- 모니터 메뉴에서 관리 대상 호스트의 보고서를 보고 작성할 수 있습니다.
- 콘텐츠 메뉴에서는 콘텐츠를 관리할 수 있습니다.
- hosts 메뉴에서는 호스트를 배포하고 관리할 수 있습니다.
- 응용 프로그램 메뉴에서 응용 프로그램 중심 배포(ACD) 플러그인을 구성할 수 있습니다.
- 구성 메뉴에서 [[구성 관리](https://docs.orcharhino.com/or/6.0/sources/configuration_management.html)](https://docs.orcharhino.com/or/6.0/sources/configuration_management.html) 도구를 구성할 수 있습니다.
- 인프라 메뉴에서 orcharhino 및 해당 관리 호스트의 인프라를 구성할 수 있습니다.
- 관리 메뉴에서 orcharhino를 관리할 수 있습니다.

## **초기 구성 워크플로**

이 섹션에 제공된 orcharhino 마인드 맵은 일반 orcharhino 설치에서 완전히 권한이 부여된 첫 번째 호스트 배포로 이동할 수 있는 워크플로를 보여줍니다.

실제로 아래 단계의 순서는 유연합니다. 예상되는 결과와 orcharhino 설치에서 이미 제공한 구성 수준에 따라 일부는 완전히 생략될 수 있습니다. 그럼에도 불구하고 그것들은 전체적으로 참조 및 정신 모델로 제시됩니다.

!https://docs.orcharhino.com/or/6.0/_images/images/first_steps_overview.svg

그래픽의 이 부분에서는 순서대로 사용할 orcharhino 관리 UI 메뉴를 보여줍니다. 인프라 메뉴, 콘텐츠 메뉴, 호스트 메뉴, 구성 메뉴, 마지막으로 호스트 메뉴입니다.

호스트를 배포하려면 먼저 orcharhino에 인프라에 대해 알려야 합니다.

!https://docs.orcharhino.com/or/6.0/_images/images/first_steps_infrastructure.svg

베어 메탈 설치에만 orcharhino를 사용할 계획이 아니라면 [[컴퓨팅 리소스 공급자](https://docs.orcharhino.com/or/6.0/sources/compute_resources.html)](https://docs.orcharhino.com/or/6.0/sources/compute_resources.html)도 구성해야 합니다. 또한 호스트를 배포할 서브넷(네트워크)을 구성해야 합니다.

다음으로, 배포할 호스트에 대한 컨텐츠를 준비합니다.

!https://docs.orcharhino.com/or/6.0/_images/images/first_steps_content.svg

Finally, configure the host deployment itself:

!https://docs.orcharhino.com/or/6.0/_images/images/first_steps_host_configuration.svg

Your hosts require appropriate installation media. You also need to tell orcharhino about any operating systems you want to deploy. Finally, you need to associate the orcharhino operating systems with appropriate templates. These steps will have been performed automatically for any operating systems you selected during step four of the [[main orcharhino installation steps](https://docs.orcharhino.com/or/6.0/sources/installation_and_maintenance/installing_orcharhino_server.html#Main_Installation_Steps)](https://docs.orcharhino.com/or/6.0/sources/installation_and_maintenance/installing_orcharhino_server.html#Main_Installation_Steps).

!https://docs.orcharhino.com/or/6.0/_images/images/first_steps_host_groups.svg

반드시 필요한 것은 아니지만 단일 호스트 그룹(배포하려는 각 호스트 유형에 대해) 내에서 이 모든 구성을 수집하는 것이 좋습니다. 이렇게 하면 호스트를 배포할 때마다 모든 옵션을 수동으로 선택하는 지루한 작업을 수행하는 대신 적절한 호스트 그룹을 선택하고 조정하여 호스트를 배포할 수 있습니다.

지금까지 수행한 모든 작업을 종합하면 이제 호스트를 배포할 준비가 되었습니다.

!https://docs.orcharhino.com/or/6.0/_images/images/first_steps_host_deployment.svg