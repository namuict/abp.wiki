탑라인 기능
[소개](https://docs.orcharhino.com/or/6.0/sources/introduction.html)의 이 섹션에서는 주요 orcharhino 기능에 대한 간략한 개요를 제공합니다. 하위 수준에서 orcharhino는 추가 플러그인의 설치 및 구성에 따라 달라질 수 있는 많은 핵심 및 선택적 기능 세트를 지원합니다.

자동 시스템 배포
orcharhino의 프로비저닝 설정을 활용하면 네트워크 기반 설치를 통해 버튼 클릭 한 번으로 사전 구성된 서버 (가상 및 물리적)를 배포 할 수 있습니다. 광범위한 일반 가상화 솔루션이 지원되며 TFTP, DHCP 및 DNS 서비스에 필요한 모든 변경 사항을 자동으로 수행할 수 있습니다. 새 서버는 orcharhino의 콘텐츠 관리에 자동으로 등록하여 의도한 서비스를 제공하는 데 필요한 추가 소프트웨어를 받을 수 있습니다. 배포가 완료되면 orcharhino는 시스템 상태 및 수명 주기 관리에 대한 보고서를 제공하여 서버 생성부터 폐기까지 함께 제공합니다.

 

웨비나 "orcharhino를 사용하여 다양한 운영 체제의 배포 자동화"

패치 및 릴리스 관리
Patch and Release Management는 인프라에 대한 패치 및 소프트웨어 업데이트를 획득, 관리 및 설치하는 프로세스를 설명합니다. 성공적인 패치 관리를 통해 눈 깜짝할 사이에 취약한 시스템을 식별하고 이러한 취약점을 수정하기 위한 조치를 취할 수 있습니다. Orcharhino는 중요한 정오표 정보와 다음 운영 체제에 이러한 정오표를 적용할 수 있는 기능을 제공합니다.

알마 리눅스

아마존 리낙스

센트OS

데비안

오라클 리눅

레드햇 엔터프라이즈 리눅스

록키 리눅스

SUSE Linux 엔터프라이즈 서버

우분투

 

웨비나 "orcharhino를 사용한 패치 및 릴리스 관리(수명 주기 및 정오표)"

Configuration Management
Configuration management describes the task of configuring and maintaining your servers. In other words, making your servers behave as they should.

A [configuration management solution](https://docs.orcharhino.com/or/6.0/sources/configuration_management.html) will keep your configuration in one centrally managed place, and allow you to scale your services rapidly. orcharhino enables you to set up a configuration management environment comprised of a wide range of different operating systems and services, while still maintaining everything in one place.

orcharhino uses [Puppet](https://docs.orcharhino.com/or/6.0/sources/configuration_management/puppet.html) as its default configuration management solution. However, it is also possible to setup or connect to an existing [Salt](https://docs.orcharhino.com/or/6.0/sources/configuration_management/salt.html) infrastructure or to use [Ansible](https://docs.orcharhino.com/or/6.0/sources/configuration_management/ansible.html).

 

Webinar "Configuration Management with Puppet and Ansible in orcharhino"

Virtualization Support
Most modern IT infrastructures make extensive use of virtualization. In addition to bare metal deploys, orcharhino supports a wide range of virtualization solutions and providers. orcharhino supports [Amazon EC2](https://docs.orcharhino.com/or/6.0/sources/compute_resources/ec2.html), [Google GCE](https://docs.orcharhino.com/or/6.0/sources/compute_resources/gce.html), libvirt, [Microsoft Azure](https://docs.orcharhino.com/or/6.0/sources/compute_resources/azure.html), Oracle Linux Virtualization Manager, oVirt, [Proxmox](https://docs.orcharhino.com/or/6.0/sources/compute_resources/proxmox.html), RHV, and [VMware vSphere](https://docs.orcharhino.com/or/6.0/sources/compute_resources/vmware.html) as [compute resource providers](https://docs.orcharhino.com/or/6.0/sources/compute_resources.html). The exact list of supported features may vary for different providers.

Application Centric Deployment
Application Centric Deployment (short: ACD) describes a fundamentally different approach to provisioning and configuring hosts. Traditionally, orcharhino has pursued a host centric approach. With an application centric approach, you can deploy and configure hosts to run an application that requires a predefined set of services using the ACD plugin.

Generally, an application consists of multiple services and therefore requires different kinds of hosts connected to each other. These hosts have dependencies on each other, for example, an application server might require a database server. ACD simplifies this process by using an Ansible playbook to describe the deployed application.

Webinar "Application Centric Deployment as a New Feature"

For more information, see the [Application Centric Deployment Guide](https://docs.orcharhino.com/or/6.0/sources/guides/application_centric_deployment.html).

Patching Hosts Using OpenSCAP
The OpenSCAP plugin allows orcharhino to collect automated vulnerability and security compliance audits from managed hosts using SCAP.

OpenSCAP Overview
Run OpenSCAP scans to ensure your managed hosts are compliant.

Use a Puppet module to install and configure the OpenSCAP client on your managed hosts. The OpenSCAP plugin uses Puppet to install and configure software on managed hosts and manage OpenSCAP content on orcharhino itself.

Distribute SCAP content to content hosts with orcharhino.

Import SCAP content into orcharhino, for example from the package. For more information on how to obtain additional SCAP content or modify existing SCAP content, see the [official OpenSCAP documentation](https://www.open-scap.org/resources/documentation/).scap-security-guide

For more information, see [Managing Security Compliance](https://docs.orcharhino.com/or/6.0/sources/guides/administering_orcharhino.html#Managing_Security_Compliance_admin) in the Administering orcharhino Guide.

 

Webinar "orcharhino and OpenSCAP Policies"

Discovering Hosts
You can use the host discovery plugin to provision already existing hosts. This is useful when orcharhino is not able to create the hosts itself.

The host discovery plugin provides an additional option to the default network boot menu, which orcharhino provides for the networks it manages. When network booting a host, select Foreman Discovery Image. This will boot a Linux system, which automatically sends facts about the system to orcharhino. These facts can be used to initiate an automatic provisioning of the host.

Managing Users
orcharhino supports advanced user management options including user groups, roles and permissions, filters, LDAP authentication, and context based restrictions.

Finally, the [context menu](https://docs.orcharhino.com/or/6.0/sources/introduction/orcharhino_management_ui.html) in the management UI is also relevant to orcharhino’s user management. User access in orcharhino is restricted based on context which represents real world organizational structures. An organization might be a business unit and a location might be a data centre.

Restricting access to different parts is convenient in order to avoid accidental changes by unauthorised personnel if your orcharhino is administered by more than one person. orcharhino provides the possibility to assign specific roles with fine-grained access filtering configurations to every user.

User Roles and User Group Roles
A role is a set of permissions that can be allocated to users or user groups. Every user has one or more roles and obtains all permissions that are defined within.

Note that you can create any number of roles fitting your needs but you have to save them first before providing them with filters.

시스템에 액세스할 수 있는 사용자 수에 따라 사용자를 개별적으로 대상으로 지정하는 대신 권한을 번들로 묶을 그룹을 만드는 것이 더 효율적일 수 있습니다.

역할 및 필터
필터는 역할의 일부이며 특정 요소, 즉 리소스 종류에 대해 허용되는 작업 집합을 설명합니다. 특정 역할을 가진 사용자가 액세스할 수 있도록 하려는 모든 리소스 종류에 대한 필터를 만들어야 합니다. 예를 들어 역할이 모든 호스트 대신 지정된 호스트 목록만 편집할 수 있도록 허용하는 리소스 유형 host의 필터를 만들 수 있습니다.

기본적으로 모든 사용자는 최소한 편집할 수 있지만 삭제할 수 없는 익명 역할의 권한을 갖습니다. 익명 역할의 권한 집합은 orcharhino 내의 모든 사용자 계정에 자동으로 부여됩니다. 이 역할을 편집하고 모든 필터를 박탈할 수도 있지만 역할 자체를 삭제할 수는 없습니다.

필터 및 리소스 종류Filters and resource types
리소스 종류는 상호 작용할 수 있는 권한이 필요한 orcharhino의 엔터티를 설명합니다. 호스트, 제품 또는 콘텐츠 보기와 같이 orcharhino에서 관리하는 리소스 유형과 유사합니다. 사용 가능한 작업 수는 각 리소스 종류에 따라 다릅니다. 거의 모든 리소스 종류에 대해 권한을 부여할 수 있는 기본 작업은 보기, 만들기, 편집 및 삭제입니다.

일부 필터는 적용하기 위해 서로 종속됩니다. 예를 들어 보고서 리소스 종류의 사용 권한은 사용자에게 orcharhino 대시보드에 대한 액세스 권한과 호스트를 볼 수 있는 권한도 있는 경우에만 유효합니다.

LDAP를 통해 사용자 계정 유효성 검사
orcharhino 사용자 계정을 관리하는 가장 편리한 방법은 orcharhino를 LDAP 서버에 연결하는 것입니다. 이렇게 하면 orcharhino 사용자의 인증 및 권한 부여 작업을 사용자 환경의 신뢰할 수 있는 소스에 위임할 수 있습니다.