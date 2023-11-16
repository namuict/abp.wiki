orcharhino는 물리적 서버와 가상 서버를 위한 완벽한 데이터 센터 관리 솔루션입니다. 주요 기능에는 자동화된 시스템 배포, 구성 관리, 패치 관리를 포함한 콘텐츠 관리가 포함됩니다. 단일 통합 인터페이스를 통해 작업을 자동화하고 호스트를 빠르게 배포할 수 있습니다.

알파벳순으로 정렬된 이 용어집은 orcharhino 관련 기술 용어의 개요를 제공합니다.

***정품 인증 키***활성화 키는 orcharhino의 콘텐츠 관리에 호스트를 등록하는 데 사용됩니다 `subscription-manager`. 이는 라이프사이클 환경, 콘텐츠 보기, 구독의 세 부분으로 구성됩니다. 정확히 하나의 라이프사이클 환경과 정확히 하나의 콘텐츠 보기와 연관되어 있지만 이는 복합 콘텐츠 보기일 수도 있습니다. 여러 컴퓨터에서 사용할 수 있으며 기존 소프트웨어 라이센스 키가 아닌 구성 정보처럼 작동합니다. 일반적으로 제품에 해당하는 하나 이상의 구독에 연결할 수 있습니다. 호스트가 지정된 키를 사용하여 등록하면 호스트에서 콘텐츠를 사용할 수 있게 됩니다. 사용 가능한 콘텐츠는 키의 콘텐츠 보기/라이프사이클 환경 조합에 있는 콘텐츠와 키 구독에 있는 콘텐츠 간의 이론적 교차점입니다.

!https://docs.orcharhino.com/or/6.0/_images/images/activation_key_simple.svg

***앤서블***[[Ansible은](https://docs.orcharhino.com/or/6.0/sources/configuration_management/ansible.html)](https://docs.orcharhino.com/or/6.0/sources/configuration_management/ansible.html) 호스트를 프로비저닝하기 위해 SSH 또는 PowerShell을 통해 에이전트 없이 실행되는 구성 관리 도구입니다. 이는 소위 *플레이북* ( `.yaml`-files)을 사용하여 구성, 배포 및 오케스트레이션을 설명합니다. orcharhino 내에서 Ansible을 관리 호스트의 구성 관리 도구로 사용할 수 있습니다. [[Ansible을 사용하면 Foreman Ansible 모듈을](https://docs.orcharhino.com/or/6.0/sources/installation_and_maintenance/using_foreman_ansible_modules.html)](https://docs.orcharhino.com/or/6.0/sources/installation_and_maintenance/using_foreman_ansible_modules.html) 사용하여 orcharhino 자체를 자동화할 수도 있습니다 .

***ARF 보고서***[[ARF(자산 보고 형식) 보고서는](https://docs.orcharhino.com/or/6.0/sources/guides/administering_orcharhino.html#Compliance_Reports_admin)](https://docs.orcharhino.com/or/6.0/sources/guides/administering_orcharhino.html#Compliance_Reports_admin) 정책이 할당된 관리 호스트에 대한 규정 준수 검색 결과입니다. 규정 준수 기준과 검색된 호스트의 통과 또는 실패 여부가 나열됩니다.

***규정 준수 정책***규정 준수 정책은 OpenSCAP 플러그인과 함께 orcharhino를 사용하는 관리 호스트에 SCAP 콘텐츠를 실제로 적용하는 것과 관련이 있습니다. orcharhino 관리 UI를 사용하여 규정 준수 정책을 생성할 수 있습니다. 규정 준수 보고서를 사용하려면 선택적으로 조정 파일을 사용하여 SCAP 콘텐츠에서 특정 XCCDF 프로필을 설정해야 합니다. 이는 감사 실행 일정과 연결되어 있으며 호스트 그룹 수에 관계없이 연결될 수 있습니다.

***컴퓨팅 리소스***컴퓨팅 [[리소스는](https://docs.orcharhino.com/or/6.0/sources/compute_resources.html)](https://docs.orcharhino.com/or/6.0/sources/compute_resources.html) orcharhino에 연결할 수 있는 외부 가상화 솔루션입니다. 일단 연결되면 orcharhino는 가상화 솔루션 내에서 인스턴스를 배포하고 관리할 수 있습니다. 컴퓨팅 리소스의 대표적인 예로는 VMware, libvirt 및 Proxmox 설치는 물론 Microsoft Azure와 같은 클라우드 공급자가 있습니다. 컴퓨팅 리소스는 인프라 메뉴를 통해 액세스할 수 있습니다.

***구성 관리***[[구성 관리는](https://docs.orcharhino.com/or/6.0/sources/configuration_management.html)](https://docs.orcharhino.com/or/6.0/sources/configuration_management.html) 관리 대상 호스트를 구성하고 유지 관리하는 작업을 설명합니다. orcharhino에서는 [[Ansible](https://docs.orcharhino.com/or/6.0/sources/configuration_management/ansible.html)](https://docs.orcharhino.com/or/6.0/sources/configuration_management/ansible.html) , [[Puppet](https://docs.orcharhino.com/or/6.0/sources/configuration_management/puppet.html)](https://docs.orcharhino.com/or/6.0/sources/configuration_management/puppet.html) 및 [[Salt를](https://docs.orcharhino.com/or/6.0/sources/configuration_management/salt.html)](https://docs.orcharhino.com/or/6.0/sources/configuration_management/salt.html) 사용하여 관리형 호스트를 구성하고 모든 것을 단일 인프라 소스로 한곳에서 유지 관리할 수 있습니다.

***콘텐츠***콘텐츠는 소프트웨어 저장소, 정오표 정보 또는 기타 파일을 설명합니다.

***콘텐츠 호스트***콘텐츠 호스트는 orcharhino 서버 또는 orcharhino 프록시로부터 콘텐츠를 받습니다. 이는 orcharhino를 구독해야 하며 항상 정확히 하나의 *콘텐츠 보기* 및 정확히 하나의 *수명 주기 환경* 과 연결됩니다 .

***콘텐츠 보기***콘텐츠 뷰는 이름이 지정되고 버전이 지정된 리포지토리 컬렉션입니다. 새 콘텐츠 보기 버전이 게시될 때마다 해당 버전에 포함된 저장소의 현재 소프트웨어 콘텐츠 상태가 고정됩니다. 기본 저장소에 대한 후속 변경 사항은 더 이상 게시된 콘텐츠 보기 버전에 영향을 미치지 않습니다.

***복합 콘텐츠 보기***복합 콘텐츠 보기에는 제품이 포함되지 않지만 다른 콘텐츠 보기가 포함되어 있어 콘텐츠 관리에 대한 보다 모듈화된 접근 방식이 가능합니다. *별도로 명시하지 않는 한, 콘텐츠 보기라는 용어는 콘텐츠 보기* 와 *복합 콘텐츠 보기를* 모두 지칭하는 데 사용됩니다 .

***전개***배포는 의도한 대상에 소프트웨어를 공급하는 것입니다. 이 프로세스는 이상적으로 자동화됩니다. orcharhino에서는 프로비저닝, 운영 체제 설치 및 구성을 포함하는 새 호스트 생성을 설명하는 데 사용됩니다.

***십장***Foreman은 orcharhino의 오픈 소스 구성 요소입니다.

***망치***[[Hammer](https://docs.orcharhino.com/or/6.0/sources/installation_and_maintenance/using_hammer_cli.html)](https://docs.orcharhino.com/or/6.0/sources/installation_and_maintenance/using_hammer_cli.html) 는 orcharhino용 명령줄 인터페이스 도구입니다. 브라우저 없이 orcharhino의 API와 직접 상호작용하는 데 사용할 수 있습니다. 특정 반복 작업을 자동화하는 데 적합하며, 또 다른 가능성은 원격 실행 또는 Ansible 모듈을 사용하는 것입니다.

***주인***호스트는 orcharhino가 관리하는 시스템입니다. 물리적일 수도 있고 가상일 수도 있습니다. 호스트는 항상 orcharhino의 정확히 하나의 콘텐츠 보기에 연결됩니다.

***호스트 그룹***호스트 그룹은 새 호스트를 구축하기 위해 미리 특정 속성을 지정하는 데 사용됩니다. 여기에는 네트워킹 및 운영 체제 정보가 포함될 수 있습니다. 또한 호스트를 그룹화하여 Ansible, Puppet 및 Salt에서 구성 관리를 통합하는 데 도움이 됩니다. 호스트 그룹은 새 호스트뿐만 아니라 기존 호스트에도 적용됩니다. 이는 활성화 키로 정의되는 콘텐츠 보기 및 수명 주기 환경을 제외합니다.

***설치 미디어***설치 미디어는 프로비저닝 프로세스 중에 기본 운영 체제를 설치하는 데 사용되는 패키지입니다. orcharhino의 설치 매체는 URL 또는 NFS 서버 위치를 통해 네트워크를 통해 액세스할 수 있어야 하는 하나 이상의 운영 체제에 대한 설치 파일을 나타냅니다. 일반적으로 미러, CD 또는 DVD 이미지입니다. 설치 매체의 URL을 로컬 복사본(예: )으로 지정하면 `http://orcharhino.example.com/pub/installation_media/`프로비저닝 시간이 향상되고 네트워크 부하가 줄어들 수 있습니다.

모든 운영 체제는 정확히 하나의 설치 미디어 경로에 의존하는 반면, 설치 미디어 경로는 동시에 여러 운영 체제를 제공할 수 있습니다. CentOS 및 RHEL의 경우 URL에 액세스할 때 입력되는 경로에 `$version`, `$major`및 키워드를 사용하여 이를 수행할 수 있습니다 . `$minor`Debian, Ubuntu 및 SLES는 이러한 변수를 지원하지 않습니다. *여러 버전의 Debian 설치 미디어를 하나의 경로에 묶을 수 있습니다. 예를 들어 Debian 10 Buster* 및 *Debian 11 Bullseye* 패키지가 포함된 저장소가 있습니다 . 이것은 우분투에서도 작동합니다.

***카텔로***Katello는 콘텐츠 관리, 즉 사용 가능한 소프트웨어 패키지를 보유하는 것을 의미하는 orcharhino용 플러그인입니다. 리포지토리에서 소프트웨어를 가져와서 다양한 버전을 저장하는 콘텐츠 관리를 Pulp에 의존합니다. 기본적으로 설치됩니다.

***카텔로 에이전트***클라이언트 측 소프트웨어를 사용하면 orcharhino 사용자가 orcharhino 관리 UI 내에서 등록된 호스트(즉, 콘텐츠 호스트)를 관리할 수 있습니다.Katello 에이전트는 Red Hat 및 SUSE 기반 시스템에 대한 패키지 작업을 지원합니다. *원격 실행* 플러그인 은 Debian 및 Ubuntu에 대한 패키지 작업을 추가로 지원합니다. 결과적으로, 패키지 작업을 위한 Katello 에이전트의 사용은 멀지 않은 미래에 원격 실행 플러그인을 위해 더 이상 사용되지 않을 것입니다.

***Katello 호스트 도구 및 Katello 호스트 도구 추적기***클라이언트 측 소프트웨어는 관리 호스트와 orcharhino 또는 orcharhino 프록시의 콘텐츠 간의 연결을 담당합니다. 현재 사용되는 리포지토리와 설치된 패키지를 orcharhino에 업로드하고 Linux 커널을 업데이트한 후 관리 호스트를 재부팅해야 하는지 여부를 알립니다. `katello-host-tools-tracer`SLES 12 이하를 실행하는 호스트에서는 사용할 수 없습니다 .

***라이프사이클 환경***라이프사이클 환경에서는 호스트가 특정 버전의 콘텐츠를 사용할 수 있는 단계를 설명합니다. *예를 들어, 수명 주기 관리* 에 대한 일반적인 시나리오는 *개발* , *테스트* 및 *프로덕션* 용 호스트를 구별하는 것입니다 . *이 시나리오에서는 호스트가 개발* , *테스트* 또는 *프로덕션* 수명주기 환경 에 할당됩니다 . 그러면 서로 다른 환경에서 동일한 소프트웨어의 서로 다른 버전을 실행할 수 있습니다. 이러한 방식으로 소프트웨어의 새 버전을 개발한 다음 *프로덕션* 환경에서 사용하기 전에 테스트할 수 있으므로 조기에 출시된 업데이트로 인해 중단될 위험이 크게 줄어듭니다.

***라이프사이클 환경 경로**라이프사이클 환경은 방향 경로* 로 구성됩니다 . 그러면 콘텐츠 보기 버전이 수명 주기 환경 경로를 통해 승격됩니다. 이전 예를 고수하면 새 콘텐츠 보기 버전이 먼저 *개발* 환경 에서 사용된 다음 *테스트* 로 승격되고 충분히 테스트된 후에 만 *프로덕션 으로 들어갑니다.* 다양한 수의 수명주기 환경을 포함하는 여러 수명주기 환경 경로를 생성할 수 있습니다. 모든 경로는 기본적으로 항상 존재하는 *라이브러리 환경에서 시작됩니다.*

***위치***위치는 orcharhino에서 관리되는 호스트를 지리적으로 분리하는 데 주로 사용되는 태그입니다. 이는 다른 도시일 수도 있고 다른 데이터 센터일 수도 있습니다.

***orcharhino 프록시***orcharhino 프록시는 orcharhino 서버와 별도의 호스트에서 실행되는 자율 orcharhino 구성 요소입니다. 클라이언트-서버 모델에서 orcharhino Server와 상호 작용합니다. orcharhino 설치는 항상 통합 스마트 프록시 기능과 함께 번들로 제공되므로 대부분의 사용 사례에서 유일한 orcharhino 프록시로 작동할 수 있습니다.

별도의 orcharhino 프록시는 orcharhino가 여러 네트워크에 걸쳐 있는 IT 인프라를 관리하는 시나리오에만 필요합니다. 이러한 시나리오에서 orcharhino 서버는 orcharhino 서버 네트워크와 다른 [[컴퓨팅 리소스 공급자가](https://docs.orcharhino.com/or/6.0/sources/compute_resources.html)](https://docs.orcharhino.com/or/6.0/sources/compute_resources.html) 있는 모든 네트워크에 orcharhino 프록시가 필요합니다 .

***조직***조직은 orcharhino에 의해 관리되는 호스트를 조직적으로 분리하는 데 사용되는 태그입니다. 이는 여러 고객이나 사업 단위를 상대할 때 특히 유용합니다.

***패치 및 릴리스 관리***패치 및 릴리스 관리는 인프라에 대한 패치 및 소프트웨어 업데이트를 획득, 관리 및 설치하는 프로세스를 설명합니다. 또한 호스트에서 사용할 수 있는 패키지 버전을 제어하고 적용 가능한 정오표에 대한 정보를 제공합니다.

***제품***제품은 각각의 정오표 정보를 포함하여 하나 이상의 콘텐츠 저장소로 구성된 컬렉션입니다. 단일 제품에는 다양한 유형의 저장소가 포함될 수 있습니다. 제품의 일부로 orcharhino에 리포지토리를 추가할 수 있습니다. 하나 이상의 제품이 콘텐츠 보기를 형성합니다. 예를 들어 `CentOS 7`및 의 번들일 수 있습니다 `CentOS 7 Client`.

***프로비저닝 템플릿***프로비저닝 템플릿은 SUSE용 *AutoYaST* 파일, Alma Linux, Amazon Linux, CentOS, Oracle Linux, Red Hat Enterprise Linux 및 Rocky Linux용 *Kickstart* 파일, 운영 체제 자동 설치에 사용되는 Debian 및 Ubuntu용 *Preseed* 파일을 자동으로 생성하는 템플릿입니다. . 이로 인해 사용자가 수동으로 입력할 필요 없이 설치 프로세스가 진행됩니다.

***펄프***Pulp는 소프트웨어 패키지 저장소를 로컬로 미러링하여 관리합니다. Katello에 대한 패치 및 컨텐츠 관리를 제공합니다.

***인형***[[Puppet](https://docs.orcharhino.com/or/6.0/sources/configuration_management/puppet.html)](https://docs.orcharhino.com/or/6.0/sources/configuration_management/puppet.html) 은 서버-클라이언트 아키텍처에서 선언적 언어를 활용하는 소프트웨어 구성 관리 도구입니다.

***PXE***PXE는 *Preboot Execution Environment* 의 약어 로, 로컬 디스크가 아닌 네트워크에서 받은 운영 체제를 부팅하는 데 사용됩니다. 호환 가능한 NIC가 필요하며 DHCP 및 TFTP를 사용합니다.

***Red Hat 구독***Red Hat 고객을 위해 orcharhino는 Red Hat 콘텐츠 관리를 위한 추가 기능을 제공합니다.

***저장소***저장소는 일반적으로 URL 형식의 단일 콘텐츠 소스입니다. orcharhino에서 소프트웨어 콘텐츠를 저장하는 최소 단위입니다. 콘텐츠를 얻으려면 일반적으로 리포지토리를 콘텐츠 소스와 동기화해야 하지만, orcharhino에 패키지를 수동으로 업로드할 수도 있습니다. *orcharhino에서 사용하려면 원격 저장소가 orcharhino에서 지원하는 유형* 이어야 합니다 . 이러한 유형은 *deb* , *yum* , *Puppet* , *Docker* 및 *file* 입니다 . 하나 이상의 저장소가 제품을 형성합니다(예 : , 및 `CentOS`번들링 ) .`CentOS OSCentOS UpdatesCentOS Extras`

***소금***[[Salt는](https://docs.orcharhino.com/or/6.0/sources/configuration_management/salt.html)](https://docs.orcharhino.com/or/6.0/sources/configuration_management/salt.html) 패키지가 설치되었거나 서비스가 실행 중인 등 정의된 특정 상태로 호스트를 유지하는 데 사용되는 모듈식 구성 관리 도구입니다. 멱등성을 가지도록 설계되었습니다. orcharhino는 구성 관리를 위해 Salt를 활용합니다.

***스캡***`.xml`SCAP(Security Content Automation Protocol)는 DataStream 형식의 파일을 나타냅니다 . 이 형식은 버전 1.2부터 SCAP 표준의 일부입니다. DataStream 파일은 호스트가 준수해야 할 보안 기준을 정의하고 여러 구성 요소를 묶을 수 있습니다.

***간단한 콘텐츠 액세스***SCA(Simple Content Access)는 구독 관리를 단순화하는 것을 목표로 합니다. 단순 콘텐츠 액세스가 활성화된 조직에서는 콘텐츠 호스트가 해당 콘텐츠에 액세스하기 위해 제품을 구독할 필요가 없습니다. 대신, 콘텐츠 호스트는 콘텐츠 보기 및 수명 주기 환경 내에 게시된 모든 저장소를 자동으로 사용합니다.

***스마트 프록시***스마트 프록시는 특정 방식으로 네트워크 트래픽을 중계하는 중간 역할을 하는 네트워크 노드입니다. 이들은 *DNS* , *DHCP* , *TFTP* 및 *CA* 기능을 제공할 뿐만 아니라 orcharhino 서버에서 관리되는 호스트로 동기화되거나 릴레이된 콘텐츠를 제공할 수도 있습니다. orcharhino 프록시는 다양한 *스마트 프록시 기능을 번들로 제공하며 Ansible 제어 노드* , *Puppet 마스터* 또는 *Salt Master* 역할을 할 수 있습니다 .

***신청***구독은 제품과 밀접하게 연결되어 있으며 특정 콘텐츠에 액세스할 수 있는 권한을 포함합니다. Red Hat 및 SUSE 제품의 사용은 사용 가능한 구독 수에 따라 제한됩니다.고급 서브스크립션 관리는 일반적으로 Red Hat 및 SUSE 제품에만 필요합니다. 다른 제품은 일반적으로 구독 횟수에 제한이 없으며 구독하는 각 콘텐츠 호스트에 자동으로 하나가 제공됩니다.

***구독 관리자***`subscription-manager`호스트가 orcharhino로부터 콘텐츠를 수신하는 데 필요한 클라이언트 애플리케이션입니다 . 구독을 활성화 및 비활성화하고 리포지토리를 활성화하거나 비활성화할 수 있습니다. 구독 관리자는 활성화 키를 사용하여 시스템을 orcharhino에 등록합니다.

***SUSE 구독***SUSE 고객을 위해 orcharhino는 SUSE 리포지토리 관리를 위한 추가 기능을 제공합니다. SCC Manager 플러그인을 사용하여 orcharhino에서 SUSE 콘텐츠를 관리할 수 있습니다.

***동기화***동기화는 외부 저장소에서 로컬 Pulp 저장소로 콘텐츠를 가져오는 프로세스를 설명합니다.

***동기화 계획***동기화 계획은 외부 콘텐츠로부터의 주기적인 동기화를 설명합니다.

***파일 조정***파일 조정은 기존 SCAP 콘텐츠에 대한 수정 사항 집합을 지정합니다. 원본 SCAP 콘텐츠 자체를 변경하지 않고 SCAP 콘텐츠를 특정 요구 사항에 맞게 조정합니다.

***가상화***[[가상화는](https://docs.orcharhino.com/or/6.0/sources/compute_resources.html)](https://docs.orcharhino.com/or/6.0/sources/compute_resources.html) VMware, Proxmox 또는 libvirt와 같은 하이퍼바이저를 사용하여 단일 하드웨어 호스트에서 다양한 애플리케이션과 함께 여러 운영 체제를 실행하는 프로세스를 설명합니다. 확장성과 비용 절감이 용이합니다.

***XCCDF 프로필***XCCDF(eXtensible Configuration Checklist Description Format) 프로필은 SCAP 콘텐츠의 구성 요소 부분입니다. XCCDF는 보안 체크리스트와 벤치마크를 작성하는 언어입니다. XCCDF 파일에는 관리 호스트 목록에 대한 보안 구성 규칙이 포함되어 있습니다.