1. Openshift 프로비저닝_Configuring Provisioning Resources

# **Openshift 프로비저닝 리소스 구성**

## **프로비저닝 컨텍스트**

프로비저닝 컨텍스트는 APB 구성 요소에 대해 지정하는 organization 과 location의 조합입니다. 구성 요소가 속한 organization 및 location은 해당 구성 요소에 대한 소유권과 액세스 권한을 설정합니다.

ABP는 ABP 구성 요소를 소유권, 목적, 콘텐츠, 보안 수준 및 기타 부서에 따라 논리적 그룹으로 나눕니다. ABP를 통해 여러 organization을 생성 및 관리하고 각 개별 조직에 구성 요소를 할당할 수 있습니다. 이렇게 하면 ABP서버가 특정 조직 내에서 호스트를 프로비저닝하고 해당 조직에 할당된 구성 요소만 사용할 수 있습니다. 조직에 대한 자세한 내용은 조직 *및 위치 관리*의 [조직 관리를](https://docs.ABP.com/or/docs/sources/guides/managing_organizations_and_locations.html#Managing_Organizations_managing-organizations-locations) 참조하십시오.

위치는 조직과 유사한 기능을 합니다. 차이점은 위치가 물리적 또는 지리적 설정을 기반으로 한다는 것입니다. 사용자는 계층 구조에서 위치를 중첩할 수 있습니다. 위치에 대한 자세한 내용은 *조직 및 위치 관리*의 [위치 관리를](https://docs.ABP.com/or/docs/sources/guides/managing_organizations_and_locations.html#Managing_Locations_managing-organizations-locations) 참조하십시오.

## **프로비전 컨텍스트 설정**

프로비저닝 컨텍스트를 설정할 때 프로비저닝 호스트에 사용할 조직과 위치를 정의합니다.

조직 및 위치 메뉴는 ABP 관리 UI의 왼쪽 상단에 있는 메뉴 표시줄에 있습니다. 사용할 조직 및 위치를 선택하지 않은 경우 메뉴에 모든 **조직** 및 **모든 위치가** 표시됩니다.

***절차***

1. 모든 조직을 클릭하고 **조직을** 선택합니다.
2. 모든 위치를 클릭하고 사용할 **위치를** 선택합니다.

각 사용자는 계정 설정에서 기본 프로비저닝 컨텍스트를 설정할 수 있습니다. ABP 관리 UI의 오른쪽 상단에 있는 사용자 이름을 클릭하고 **내 계정을** 선택하여 사용자 계정 설정을 편집합니다.

***CLI 절차***

- CLI를 사용하는 경우 또는 및 또는 중 하나를 옵션으로 포함합니다. 예를 들어:`-organization-organization-label-location-location-id`
    
    `# hammer host list --organization "*My_Organization*" --location "*My_Location*"`
    
    이 명령은 및 에 할당된 호스트를 출력합니다.`My_OrganizationMy_Location`
    

## **운영 체제 만들기**

운영 체제는 ABP 서버가 호스트에 기본 운영 체제를 설치하는 방법을 정의하는 자원 콜렉션입니다. 운영 체제 항목은 이전에 정의된 리소스(예: 설치 미디어, 파티션 테이블, 프로비저닝 템플릿 등)를 결합합니다.

다음 절차에 따라 운영 체제를 추가할 수 있습니다. ABP 관리 UI 대신 CLI를 사용하려면 [CLI 프로시저](https://docs.ABP.com/or/docs/sources/guides/alma_linux/provisioning_hosts/configuring_provisioning_resources.html#cli-creating-operating-systems_provisioning)를 참조하십시오.

***절차***

1. ABP 관리 UI에서 **호스트** > 운영 체제로 이동하고 **새 운영 체제**를 클릭합니다.
2. **이름** 필드에 운영 체제 항목을 나타내는 이름을 입력하십시오.
3. Major(주요) 필드에 운영 체제의 **주** 버전에 해당하는 번호를 입력합니다.
4. **Minor** 필드에 운영 체제의 부 버전에 해당하는 번호를 입력합니다.
5. Description(**설명**) 필드에 운영 체제에 대한 설명을 입력합니다.
6. **제품군** 목록에서 운영 체제의 제품군을 선택합니다.
7. 루트 암호 **해시 목록에서 루트 암호**의 인코딩 방법을 선택합니다.
8. **아키텍처** 목록에서 운영 체제가 사용하는 아키텍처를 선택합니다.
9. **파티션 테이블** 탭을 클릭하고 이 운영 체제에 적용할 수 있는 파티션 테이블을 선택합니다.
10. 설치 미디어 탭을 클릭하고 설치 미디어 소스에 대한 정보를 입력합니다. 자세한 내용은 [ABP에 설치 미디어 추가를](https://docs.ABP.com/or/docs/sources/guides/alma_linux/provisioning_hosts/configuring_provisioning_resources.html#adding-installation-media_provisioning) 참조하십시오.
11. **Templates**(템플릿) 탭을 클릭하고 운영 체제에서 사용할 **PXELinux** 템플릿, **Provisioning 템플릿** 및 **Finish 템플릿을** 선택합니다. 프로비저닝에 iPXE를 사용하려는 경우 다른 템플릿(예: **iPXE 템플릿**)을 선택할 수 있습니다.
12. 매개 **변수 탭에서 매개** 변수를 추가하고, **문자열** 유형을 선택하고, 값을 입력합니다.`or_client_repo_url\http://*ABP.example.com*/pulp/repos/*My_Organization*/Library/custom/*My_OS_Client*/*My_OS_Client_Version*/`
    
    ABP 프록시를 통해 호스트를 프로비저닝하려면 ABP 서버에 있는 콘텐츠의 **게시된 위치** 경로가 포함된 매개 변수를 사용해야 합니다. ABP 프록시는 ABP 프록시의 FQDN을 추가하여 호스트의 콘텐츠 소스 설정에 따라 URL을 생성합니다.`or_client_repo_path`
    
13. **Submit(제출**)을 클릭하여 프로비저닝 템플릿을 저장합니다.

***CLI 절차***

- 다음 명령을 사용하여 운영 체제를 만듭니다.`hammer os create`
    
    `# hammer os create \
    --architectures "x86_64" \
    --description "*My_Custom_Operating_System*" \
    --family "Red Hat" \
    --major 9 \
    --media "Red Hat" \
    --minor 1 \
    --name "Alma Linux" \
    --partition-tables "*My_Partitioning_Table*" \
    --provisioning-templates "*My_Provisioning_Template*"`
    

## **여러 운영 체제의 세부 정보 업데이트**

이 프로시저를 사용하여 여러 운영 체제의 세부사항을 업데이트하십시오. 이 예에서는 각 운영 체제에 파티션 테이블(, 구성 템플릿)과 프로비저닝 템플릿()을 할당하는 방법을 보여줍니다.`Kickstart defaultKickstart default PXELinuxKickstart Default`

***절차***

1. ABP 서버에서 다음 Bash 스크립트를 실행합니다.
    
    ```
    PARTID=$(hammer --csv partition-table list | grep "Kickstart default," | cut -d, -f1)
    PXEID=$(hammer --csv template list --per-page=1000 | grep "Kickstart default PXELinux" | cut -d, -f1)
    SATID=$(hammer --csv template list --per-page=1000 | grep "provision" | grep ",Kickstart default" | cut -d, -f1)
    
    for iin $(hammer --no-headers --csv os list | awk -F, {'print $1'})
    do
       hammer partition-table add-operatingsystem --id="${PARTID}" --operatingsystem-id="${i}"
       hammer template add-operatingsystem --id="${PXEID}" --operatingsystem-id="${i}"
       hammer os set-default-template --id="${i}" --config-template-id=${PXEID}
       hammer os add-config-template --id="${i}" --config-template-id=${SATID}
       hammer os set-default-template --id="${i}" --config-template-id=${SATID}
    done
    ```
    
    !https://docs.ABP.com/or/docs/sources/guides/alma_linux/provisioning_hosts/img/octicons-16.svg#view-clippy
    
2. 업데이트된 운영 체제에 대한 정보를 표시하여 운영 체제가 올바르게 업데이트되었는지 확인합니다.
    
    `# hammer os info --id *1*`
    

## **아키텍처 만들기**

ABP의 아키텍처는 호스트와 운영 체제의 논리적 그룹을 나타냅니다. 아키텍처는 호스트가 Puppet으로 체크인할 때 ABP에 의해 자동으로 생성됩니다. 기본 i386 및 x86_64 아키텍처는 이미 ABP에 사전 설정되어 있습니다.

다음 절차에 따라 ABP에서 아키텍처를 작성하십시오.

***절차***

1. ABP 관리 UI에서 **Hosts** > **Architectures(호스트** 아키텍처)로 이동하고 **Create Architecture(아키텍처 생성**)를 클릭합니다.
2. **이름** 필드에 아키텍처의 이름을 입력합니다.
3. **Operating Systems**(운영 체제) 목록에서 운영 체제를 선택합니다. 사용할 수 있는 항목이 없는 경우 **호스트** > **운영 체제**에서 만들고 할당할 수 있습니다.
4. **Submit(제출**)을 클릭합니다.

***CLI 절차***

- 아키텍처를 생성하는 명령을 입력합니다. 이 아키텍처를 포함하는 이름과 운영 체제를 지정합니다.`hammer architecture create`
    
    `# hammer architecture create \
    --name "*My_Architecture*" \
    --operatingsystems "*My_Operating_System*"`
    

## **하드웨어 모델 만들기**

이 절차를 사용하여 ABP에서 하드웨어 모델을 작성하여 호스트가 사용하는 하드웨어 모델을 지정할 수 있습니다.

***절차***

1. ABP 관리 UI에서 **호스트** > **하드웨어** 모델로 이동하고 **모델 생성**을 클릭합니다.
2. Name(**이름**) 필드에 하드웨어 모델의 이름을 입력합니다.
3. 선택적으로, **Hardware Model(하드웨어 모델**) 및 **Vendor Class(공급업체 클래스**) 필드에 시스템에 해당하는 정보를 입력할 수 있습니다.
4. Info(**정보**) 필드에 하드웨어 모델에 대한 설명을 입력합니다.
5. **Submit(제출**)을 클릭하여 하드웨어 모델을 저장합니다.

***CLI 절차***

- 명령을 사용하여 하드웨어 모델을 만듭니다. 유일한 필수 매개 변수는 입니다. 선택적으로, 옵션이 있는 하드웨어 모델, 옵션이 있는 공급업체 클래스, 옵션이 있는 설명을 입력합니다.`hammer model create-name-hardware-model-vendor-class-info`
    
    `# hammer model create \
    --hardware-model "*My_Hardware_Model*" \
    --info "*My_Description*" \
    --name "*My_Hardware_Model_Name*" \
    --vendor-class "*My_Vendor_Class*"`
    

## **호스트 운영 체제에 동기화된 Kickstart 리포지토리 사용**

ABP에는 프로비저닝된 호스트의 운영 체제를 설치하는 데 사용하는 동기화된 킥스타트 리포지토리 세트가 포함되어 있습니다. 저장소 추가에 대한 자세한 내용은 *콘텐츠 관리*의 [저장소 동기화](https://docs.ABP.com/or/docs/sources/guides/alma_linux/managing_content/importing_content.html#Synchronizing_Repositories_content-management)를 참조하십시오.

이 절차를 사용하여 킥스타트 리포지토리를 설정합니다.

**필수 구성 요소**

프로비저닝하기 전에 **BaseOS**와 **Appstream Kickstart**를 모두 활성화해야 합니다.

***절차***

1. 기존 컨텐츠 뷰에 사용하고자 하는 동기화된 킥스타트 리포지터리를 추가하거나, 새로운 컨텐츠 뷰를 생성하고 킥스타트 리포지터리를 추가합니다.
    
    Alma Linux 8의 경우 Alma Linux 8 for x86_64 - AppStream Kickstart x86_64 8 및 **Alma Linux 8 for x86_64 - BaseOS Kickstart x86_64 8** 리포지토리를 모두 추가해야 합니다.
    
    연결이 끊긴 환경을 사용하는 경우 Alma Linux 바이너리 DVD에서 Kickstart 리포지토리를 가져와야 합니다. 자세한 내용은 *컨텐츠 관리*의 [킥스타트 리포지토리 가져오기](https://docs.ABP.com/or/docs/sources/guides/alma_linux/managing_content/managing_custom_file_type_content.html#Importing_Kickstart_Repositories_content-management)를 참조하십시오.
    
2. 킥스타트 저장소가 추가된 컨텐츠 보기의 새 버전을 게시하고 필요한 라이프사이클 환경으로 승격합니다. 자세한 내용은 콘텐츠 *관리*의 [콘텐츠 보기 관리를](https://docs.ABP.com/or/docs/sources/guides/alma_linux/managing_content/managing_content_views.html#Managing_Content_Views_content-management) 참조하십시오.
3. 호스트를 만들 때 **Operating System(운영 체제**) 탭의 **Media Selection(미디어 선택**)에서 **Synced Content(동기화된 콘텐츠**) 확인란을 선택합니다.

킥스타트 트리를 보려면, 다음 명령을 입력하십시오:

`# hammer medium list --organization "*My_Organization*"`

## **ABP에 설치 미디어 추가**

설치 매체는 ABP 서버가 외부 저장소의 시스템에 기본 운영 체제를 설치하는 데 사용하는 패키지의 소스입니다.

설치 미디어는 운영 체제 설치 트리 형식이어야 하며 HTTP URL을 통해 설치 프로그램을 호스팅하는 컴퓨터에서 액세스할 수 있어야 합니다. 설치 미디어 메뉴에서 호스트 > **이동하여** **설치** 미디어를 볼 수 있습니다.

설치 매체를 사용하여 여러 호스트에 운영 체제를 설치할 때 다운로드 성능을 향상시키려면 가장 가까운 미러 또는 로컬 복사본을 가리키도록 설치 매체의 **경로를** 수정해야 합니다.

ABP 관리 UI 대신 CLI를 사용하려면 [CLI 프로시저](https://docs.ABP.com/or/docs/sources/guides/alma_linux/provisioning_hosts/configuring_provisioning_resources.html#cli-adding-installation-media_provisioning)를 참조하십시오.

***절차***

1. ABP 관리 UI에서 **호스트** > **설치 미디어**로 이동하고 **매체 생성**을 클릭합니다.
2. **이름** 필드에 설치 매체 항목을 나타내는 이름을 입력하십시오.
3. **경로**에 설치 트리가 포함된 URL 또는 NFS 공유를 입력합니다. 경로에서 다음 변수를 사용하여 여러 다른 시스템 아키텍처 및 버전을 나타낼 수 있습니다.
    - `$arch` – 시스템 아키텍처.
    - `$version` – 운영 체제 버전입니다.
    - `$major` – 운영 체제 주 버전입니다.
    - `$minor` – 운영 체제 부 버전.
        
        HTTP 경로 예:
        
        `http://download.example.com/alma_linux/$version/Server/$arch/os/`
        
        NFS 경로 예:
        
        `nfs://download.example.com:/alma_linux/$version/Server/$arch/os/`
        
        ABP 프록시의 동기화된 콘텐츠는 항상 HTTP 경로를 사용합니다. ABP 프록시 관리 컨텐츠는 NFS 경로를 지원하지 않습니다.
        
4. **Operating system family** 목록에서 설치 매체의 분배 또는 제품군을 선택합니다. Alma Linux는 가족에 속합니다.`Red Hat`
5. Organizations(**조직**) 및 **Locations(위치**) 탭을 클릭하여 프로비저닝 컨텍스트를 변경합니다. ABP Server는 설정된 프로비저닝 컨텍스트에 설치 매체를 추가합니다.
6. **Submit(제출**)을 클릭하여 설치 매체를 저장합니다.

|  | ATIX AG는 설치 미디어용 파일 저장소를 제공합니다. 로컬 설치 미디어를 사용하여 연결이 끊긴 환경에서 호스트를 프로비저닝하도록 동기화할 수 있습니다. 업스트림 URL 목록은 ATIX 서비스 포털에서 https://atixservice.zendesk.com/hc/de/articles/7044086506908 참조하세요.
ATIX AG는 파일 저장소로 다음과 같은 설치 미디어를 제공합니다.
• 데비안 9
• 데비안 10
• 데비안 11
• 우분투 18.04
• 우분투 20.04 |
| --- | --- |

***CLI 절차***

- 다음 명령을 사용하여 설치 미디어를 만듭니다.`hammer medium create`
    
    `# hammer medium create \
    --locations "*My_Location*" \
    --name "*My_OS*" \
    --organizations "*My_Organization*" \
    --os-family "Redhat" \
    --path "http://download.example.com/alma_linux/$version/Server/$arch/os/"`
    

## **파티션 테이블 만들기**

파티션 테이블은 ABP 서버가 새 호스트에서 사용 가능한 디스크를 구성하는 방법을 정의하는 템플리트 유형입니다. 파티션 테이블은 프로비저닝 템플릿과 동일한 ERB 구문을 사용합니다. ABP에는 를 포함하여 사용할 기본 파티션 테이블 집합이 포함되어 있습니다. 파티션 테이블 항목을 편집하여 선호하는 파티션 구성표를 구성하거나 파티션 테이블 항목을 만들어 운영 체제 항목에 추가할 수도 있습니다.`Kickstart default`

ABP 관리 UI 대신 CLI를 사용하려면 [CLI 프로시저](https://docs.ABP.com/or/docs/sources/guides/alma_linux/provisioning_hosts/configuring_provisioning_resources.html#cli-creating-partition-tables_provisioning)를 참조하십시오.

***절차***

1. ABP 관리 UI에서 **호스트** > 파티션 테이블로 이동하고 **파티션 테이블 만들기**를 클릭합니다.
2. **이름** 필드에 파티션 테이블의 이름을 입력합니다.
3. 템플릿이 새 조직 또는 위치와 자동으로 연결되도록 설정하려면 **기본값** 확인란을 선택합니다.
4. 템플릿을 다른 파티션 테이블에 재사용 가능한 스니펫으로 식별하려면 **스니펫** 확인란을 선택합니다.
5. **Operating System Family(운영 체제** 제품군) 목록에서 파티션 레이아웃의 배포 또는 제품군을 선택합니다. Alma Linux는 가족에 속합니다.`Red Hat`
6. **Template editor(템플릿 편집기**) 필드에 디스크 파티션의 레이아웃을 입력합니다. 예를 들어:
    
    `zerombr
    clearpart --all --initlabel
    autopart`
    
    템플릿 파일 브라우저를 사용하여 **템플릿** 파일을 업로드할 수도 있습니다.
    
    레이아웃의 형식은 의도한 운영 체제의 형식과 일치해야 합니다. 예를 들어, Alma Linux에는 킥스타트 파일과 일치하는 레이아웃이 필요합니다.
    
7. **Audit Comment** 필드에서 파티션 레이아웃에 대한 변경 사항 요약을 추가합니다.
8. Organizations(**조직)** 및 **Locations(위치**) 탭을 클릭하여 파티션 테이블과 연결할 다른 프로비저닝 컨텍스트를 추가합니다. ABP는 파티션 테이블을 현재 프로비저닝 컨텍스트에 추가합니다.
9. **Submit(제출**)을 클릭하여 파티션 테이블을 저장합니다.

***CLI 절차***

1. CLI를 사용하여 파티션 테이블을 생성하기 전에 파티션 레이아웃이 포함된 일반 텍스트 파일을 생성합니다. 이 예제에서는 파일을 사용합니다.`~/my_partition_table`
2. 다음 명령을 사용하여 설치 미디어를 만듭니다.`hammer partition-table create`
    
    `# hammer partition-table create \
    --file "*path/to/my_partition_table*" \
    --locations "*My_Location*" \
    --name "*My_Partition_Table*" \
    --organizations "*My_Organization*" \
    --os-family "Redhat" \
    --snippet false`
    

## **동적 파티션 예제**

다음 섹션에서는 Anaconda 킥스타트 템플릿을 사용하여 Anaconda가 전체 디스크를 지우고, 자동으로 파티션을 분할하고, 하나의 파티션을 최대 크기로 확대한 다음, 프로비저닝 프로세스의 다음 이벤트 시퀀스로 진행하도록 지시합니다.

`zerombr
clearpart --all --initlabel
autopart <%= host_param('autopart_options') %>`

동적 파티셔닝은 설치 프로그램에 의해 실행됩니다. 따라서 노드의 런타임 정보(예: 디스크 크기, 드라이브 수, 공급업체 또는 제조업체)에 따라 디스크를 분할하는 방법을 지정하는 고유한 규칙을 작성할 수 있습니다.

서버를 프로비전하고 동적 분할을 사용하려면 다음 예제를 템플릿으로 추가합니다. 항목이 포함되면 템플릿의 컨텐츠가 셸 스립렛에 로드되고 생성된 다음 Kickstart 파티셔닝 섹션에 포함됩니다.`#Dynamic%pre/tmp/diskpart.cfg`

`#Dynamic (do not remove this line)

MEMORY=$((`grep MemTotal: /proc/meminfo | sed 's/^MemTotal: *//'|sed 's/ .*//'` / 1024))
if [ "$MEMORY" -lt 2048 ]; then
    SWAP_MEMORY=$(($MEMORY * 2))
elif [ "$MEMORY" -lt 8192 ]; then
    SWAP_MEMORY=$MEMORY
elif [ "$MEMORY" -lt 65536 ]; then
    SWAP_MEMORY=$(($MEMORY / 2))
else
    SWAP_MEMORY=32768
fi

cat <<EOF > /tmp/diskpart.cfg
zerombr yes
clearpart --all --initlabel
part /boot --fstype ext4 --size 200 --asprimary
part swap --size "$SWAP_MEMORY"
part / --fstype ext4 --size 1024 --grow
EOF`

## **프로비저닝 템플릿**

프로비저닝 템플릿은 ABP 서버가 호스트에 운영 체제를 설치하는 방법을 정의합니다.

ABP에는 많은 템플릿 예제가 포함되어 있습니다. ABP 관리 UI에서 **호스트** > **프로비저닝 템플릿**으로 이동하여 확인합니다. 템플릿을 생성하거나 템플릿을 복제하고 복제본을 편집할 수 있습니다. 템플릿에 대한 도움말을 보려면 **호스트** > **프로비저닝 템플릿** > **템플릿 만들기** > **도움말**로 이동하십시오.

템플릿은 ERB(Embedded Ruby) 구문을 허용합니다. 자세한 내용은 *호스트 관리*의 [템플릿 작성 참조](https://docs.ABP.com/or/docs/sources/guides/alma_linux/managing_hosts/template_writing_reference.html#Template_Writing_Reference_managing-hosts)를 참조하십시오.

프로비저닝 템플릿을 다운로드할 수 있습니다. 템플릿을 다운로드하려면 먼저 디버그 인증서를 만들어야 합니다. 자세한 내용은 *조직 및 위치 관리*의 [조직 디버그 인증서 만들기](https://docs.ABP.com/or/docs/sources/guides/managing_organizations_and_locations.html#Creating_an_Organization_Debug_Certificate_managing-organizations-locations)를 참조하십시오.

ABP Server와 Git 리포지토리 또는 로컬 디렉터리 간에 템플릿을 동기화할 수 있습니다. 자세한 내용은 *Managing Hosts(호스트 관리*)의 [Synchronizing Templates Repositories(템플릿 저장소 동기화](https://docs.ABP.com/or/docs/sources/guides/alma_linux/managing_hosts/synchronizing_template_repositories.html#Synchronizing_Templates_Repositories_managing-hosts))를 참조하십시오.

템플릿에 적용된 변경 내역을 보려면 **호스트** > 프로비저닝 템플릿으로 이동하여 **템플릿** 중 하나를 선택하고 **기록을** 클릭합니다. **Revert(되돌리**기)를 클릭하여 콘텐츠를 이전 버전으로 재정의합니다. 이전 변경 사항으로 되돌릴 수도 있습니다. **차이 표시**를 클릭하여 특정 변경 사항에 대한 정보를 확인합니다.

- **Template Diff**(템플릿 차이) 탭에는 프로비저닝 템플릿의 본문에 변경 내용이 표시됩니다.
- **세부 정보** 탭에는 템플릿 설명의 변경 사항이 표시됩니다.
- **기록** 탭에는 템플릿을 변경한 사용자와 변경 날짜가 표시됩니다.

## **프로비저닝 템플릿의 유형Types of Provisioning Templates**

다양한 유형의 프로비저닝 템플릿이 있습니다.

***제공***프로비저닝 프로세스에 대한 기본 템플릿입니다. 예를 들어, 킥스타트 템플릿이 있습니다.***PXELinux, PXEGrub, PXEGrub2***호스트가 올바른 커널 옵션과 함께 설치 프로그램을 사용하도록 서브넷과 연결된 ABP 프록시에 배포되는 PXE 기반 템플릿입니다. BIOS 프로비저닝의 경우 **PXELinux** 템플릿을 선택합니다. UEFI 프로비저닝의 경우 **PXEGrub2**를 선택합니다.***끝내다***기본 프로비저닝 프로세스가 완료될 때 SSH 연결을 사용하여 실행할 사후 구성 스크립트입니다. 마무리 템플릿은 user_data 지원하지 않는 가상 또는 클라우드 환경에서 이미지 기반 프로비저닝에만 사용할 수 있습니다. 이미지를 Foreman 검색 이미지라고도 하는 Foreman 검색 ISO와 혼동하지 마십시오. 이 컨텍스트의 이미지는 쉽게 배포할 수 있도록 가상화된 환경에 설치된 이미지입니다.
종료 스크립트가 리턴 코드와 함께 성공적으로 종료되면 ABP는 코드를 성공으로 처리하고 호스트는 빌드 모드를 종료합니다. *콜백* HTTP 호출을 사용하는 빌드 모드가 있는 몇 가지 종료 스크립트가 있습니다. 이러한 스크립트는 이미지 기반 프로비저닝에 사용되지 않고 Debian, Ubuntu 및 BSD와 같은 운영 체제 설치의 사후 구성에 사용됩니다.`0`***user_data***시드 데이터라고도 하는 사용자 지정 데이터를 허용하는 공급자에 대한 사후 구성 스크립트입니다. user_data 템플릿을 사용하여 클라우드 또는 가상화된 환경에서만 가상 머신을 프로비저닝할 수 있습니다. 이 템플릿에서는 ABP가 호스트에 연결할 수 있어야 합니다. 클라우드 또는 가상화 플랫폼은 데이터를 이미지에 전달하는 역할을 합니다.
프로비저닝하려는 이미지에 데이터를 읽을 수 있는 소프트웨어가 설치되어 있고 부팅 중에 시작하도록 설정되어 있는지 확인합니다. 예를 들어 YAML 입력이 필요한 경우 또는 JSON 입력이 필요한 경우입니다.`cloud-initignition`***cloud_init***VMWare와 같은 일부 환경에는 사용자 지정 데이터를 지원하지 않거나 사용자 지정 중에 수행할 수 있는 작업을 제한하는 자체 데이터 형식이 있습니다. 이 경우 HTTP 또는 HTTPS를 통해 ABP에서 직접 템플리트를 다운로드하려고 시도하는 플러그인을 사용하여 cloud-init 클라이언트를 구성할 수 있습니다. 이 기술은 모든 환경에서 사용할 수 있으며 가상화하는 것이 좋습니다.`foreman`
템플릿을 사용하려면 다음 요구 사항을 충족해야 합니다.`cloud_init`
• 프로비저닝하려는 이미지에 데이터를 읽을 수 있는 소프트웨어가 설치되어 있고 부팅 중에 시작하도록 설정되어 있는지 확인합니다.
• 프로비저닝된 호스트는 호스트의 프로비저닝 인터페이스 IP와 일치하는 IP 주소에서 ABP에 연결할 수 있습니다.
cloud-init는 NAT 뒤에서 작동하지 않습니다.***부트디스크***PXE가 없는 부팅 방법에 대한 템플릿입니다.***커널 실행(kexec)***PXE가 없는 부팅 방법을 위한 커널 실행 템플릿입니다.***각본***기본적으로 사용되지 않지만 사용자 지정 작업에 유용한 임의의 스크립트입니다.***증권 시세 표시기***제로 터치 프로비저닝 템플릿.***POAP (팝)***PowerOn 자동 프로비저닝 템플릿.***아이픽스(iPXE)***PXELinux 대신 사용할 또는 환경에 대한 템플릿입니다.`iPXEgPXE`

## **프로비저닝 템플릿 만들기**

프로비저닝 템플릿은 ABP 서버가 호스트에 운영 체제를 설치하는 방법을 정의합니다. 다음 절차에 따라 새 프로비저닝 템플릿을 만듭니다.

***절차***

1. ABP 관리 UI에서 **호스트** > **프로비저닝** 템플릿으로 이동하고 **템플릿 생성**을 클릭합니다.
2. **이름** 필드에 프로비저닝 템플릿의 이름을 입력합니다.
3. 필요에 따라 나머지 필드를 채웁니다. **도움말** 탭에서는 템플릿 구문에 대한 정보를 제공하고 템플릿 내의 다양한 개체 형식에서 호출할 수 있는 사용 가능한 함수, 변수 및 메서드에 대해 자세히 설명합니다.

***CLI 절차***

1. CLI를 사용하여 템플릿을 생성하기 전에 템플릿이 포함된 일반 텍스트 파일을 생성합니다. 이 예제에서는 파일을 사용합니다.`~/my-template`
2. 명령을 사용하여 템플릿을 만들고 다음 옵션을 사용하여 유형을 지정합니다.`hammer template create-type`
    
    `# hammer template create \
    --file ~/my-template \
    --locations "*My_Location*" \
    --name "*My_Provisioning_Template*" \
    --organizations "*My_Organization*" \
    --type provision`
    

## **프로비저닝 템플릿 복제**

프로비저닝 템플릿은 ABP 서버가 호스트에 운영 체제를 설치하는 방법을 정의합니다. 이 절차를 사용하여 템플릿을 복제하고 복제본에 업데이트를 추가합니다.

***절차***

1. ABP 관리 UI에서 **호스트** > **프로비저닝 템플릿**으로 이동하여 사용할 템플릿을 검색합니다.
2. Clone(복제)을 클릭하여 템플릿을 **복제**합니다.
3. **이름** 필드에 프로비저닝 템플릿의 이름을 입력합니다.
4. **기본값** 확인란을 선택하여 템플릿이 새 조직 또는 위치에 자동으로 연결되도록 설정합니다.
5. **Template editor** 필드에 프로비저닝 템플릿의 본문을 입력합니다. 템플릿 파일 브라우저를 사용하여 **템플릿** 파일을 업로드할 수도 있습니다.
6. **Audit Comment** 필드에 감사 목적으로 프로비저닝 템플릿에 대한 변경 사항 요약을 입력합니다.
7. Type(**유형**) 탭을 클릭하고 템플릿이 스니펫인 경우 **Snippet(스니펫**) 확인란을 선택합니다. 코드 조각은 독립 실행형 프로비저닝 템플릿이 아니라 다른 프로비저닝 템플릿에 삽입할 수 있는 프로비저닝 템플릿의 일부입니다.
8. **유형** 목록에서 템플릿의 유형을 선택합니다. 예를 들어 **프로비저닝 템플릿**입니다.
9. **연결** 탭을 클릭하고 적용 가능한 운영 체제 목록에서 프로비저닝 템플릿과 연결할 **운영 체제**의 이름을 선택합니다.
10. 필요한 경우 **조합 추가**를 클릭하고 호스트 그룹 목록에서 호스트 그룹을 선택하거나 환경 목록에서 환경을 선택하여 프로비저닝 템플릿을 **호스트 그룹** 및 **환경**과 연결합니다.
11. **조직** 및 **위치** 탭을 눌러 템플릿에 컨텍스트를 추가합니다.
12. **Submit(제출**)을 클릭하여 프로비저닝 템플릿을 저장합니다.

## **사용자 지정 프로비저닝 코드 조각 만들기**

사용자 지정 프로비저닝 코드 조각을 사용하면 호스트 프로비저닝 중에 사용자 지정 코드를 실행할 수 있습니다. 프로비저닝 프로세스 전/후에 코드를 실행할 수 있습니다.

***전제 조건***

- 프로비저닝 템플릿에 따라 사용자 지정 프로비저닝 스니펫을 포함하는 데 사용할 수 있는 여러 사용자 지정 스니펫 후크가 있습니다. 먼저 프로비저닝 템플릿을 확인하여 사용할 수 있는 사용자 지정 코드 조각을 확인해야 합니다.

***절차***

1. ABP 관리 UI에서 **호스트** > **프로비저닝** 템플릿으로 이동하고 **템플릿 생성**을 클릭합니다.
2. **이름** 필드에 사용자 지정 프로비저닝 코드 조각의 이름을 입력합니다. 이름은 사용자 지정 프로비저닝 코드 조각 포함을 지원하는 프로비저닝 템플릿의 이름으로 시작해야 합니다.
    - 프로비저닝 템플릿의 이름에 'custom pre'를 추가하여 호스트를 프로비저닝하기 전에 코드를 실행합니다.
    - 프로비저닝 템플릿의 이름에 'custom post'를 추가하여 호스트를 프로비저닝한 후 코드를 실행합니다.
3. Type(**유형**) 탭에서 **Snippet(코드 조각**)을 선택합니다.
4. **Submit(제출**)을 클릭하여 사용자 지정 프로비저닝 코드 조각을 만듭니다.

***CLI 절차***

1. CLI를 사용하여 템플릿을 생성하기 전에 사용자 지정 코드 조각이 포함된 일반 텍스트 파일을 생성합니다.
2. 다음을 사용하여 템플릿을 만듭니다.`hammer`
    
    `# hammer template create \
    --file "*/path/to/My_Snippet*" \
    --locations "*My_Location*" \
    --name "*My_Template_Name_custom_pre" \
    --organizations "_My_Organization*" \
    --type snippet`
    

## **Alma Linux에 대한 사용자 지정 프로비저닝 코드 조각 예제Custom Provisioning Snippet Example for Alma Linux**

코드 조각을 사용하여 호스트를 프로비저닝한 직후 프로비저닝 템플릿 내에서 외부 API를 호출할 수 있습니다.`Custom Post`

***`Kickstart default finish custom post` Alma Linux의 예***

`echo "Calling API to report successful host deployment"

yum install -y curl ca-certificates

curl -X POST \
-H "Content-Type: application/json" \
-d '{"name": "<%= @host.name %>", "operating_system": "<%= @host.operatingsystem.name %>", "status": "provisioned",}' \
"https://api.example.com/"`

## **프로비저닝 중 katello-host-tools-tracer 설치**

이 패키지는 ABP 서버 및 ABP 프록시의 컨텐츠와 관리 호스트 간의 연결을 담당합니다. 현재 사용 중인 리포지토리와 설치된 패키지를 ABP에 업로드합니다. 패키지는 Linux 커널과 같은 패키지를 업데이트한 후 서비스를 다시 시작해야 하거나 관리 호스트 자체를 재부팅해야 하는 경우 ABP 신호를 보냅니다.`katello-host-toolskatello-host-tools-tracernginx`

***절차***

1. ABP 관리 UI에서 호스트를 프로비저닝하는 데 사용 중인 호스트 그룹으로 이동합니다.
    
    매개 변수 계층의 모든 수준(예: 개별 호스트, 호스트 그룹 또는 운영 체제)에 매개 변수를 추가할 수 있습니다.
    
2. name , type 및 value 가 있는 매개 변수를 추가합니다.`redhat_install_host_tracer_toolsbooleantrue`
3. ABP 관리 UI에서 호스트를 프로비저닝하는 데 사용 중인 프로비저닝 템플릿으로 이동합니다.
4. 설치할 코드 조각을 참조해야 합니다.`katello-host-tools-tracer`
    
    `<%= snippet 'redhat_register' %>`
    
    배포 후 ABP는 관리 호스트에 AND를 자동으로 설치합니다.`katello-host-toolskatello-host-tools-tracer`
    

## **katello-host-tools-tracer 수동 설치**

이 패키지는 ABP 서버 및 ABP 프록시의 컨텐츠와 관리 호스트 간의 연결을 담당합니다. 현재 사용 중인 리포지토리와 설치된 패키지를 ABP에 업로드합니다. 패키지는 Linux 커널과 같은 패키지를 업데이트한 후 서비스를 다시 시작해야 하거나 관리 호스트 자체를 재부팅해야 하는 경우 ABP 신호를 보냅니다.`katello-host-toolskatello-host-tools-tracernginx`

***절차***

1. ABP 관리 UI에서 **> 작업 모니터링**으로 이동합니다.
2. **작업 실행을** 클릭합니다.
3. **Job category(작업 범주**) 드롭다운 메뉴에서 을 선택합니다.`Commands`
4. **Job template(작업 템플릿**) 드롭다운 메뉴에서 을 선택합니다.`Run Command - SSH Default`
5. **Search Query(검색 쿼리**) 필드에서 관리 호스트(예: Alma Linux를 실행하는 모든 호스트)를 필터링합니다.
    
    `os = AlmaLinux`
    
    또는 를 사용하여 특정 호스트를 필터링할 수도 있습니다.`name = my-host.example.com`
    
6. **Command** 필드에 패키지를 설치하는 명령을 입력합니다.`katello-host-tools-tracer`
    
    `# dnf install -y katello-host-tools-tracer`
    
7. **Submit(제출**)을 클릭하여 패키지를 설치합니다.

## **컴퓨트 프로파일 생성**

컴퓨팅 프로파일을 사용하여 CPU, 메모리 및 스토리지와 같은 가상 시스템 하드웨어 세부 정보를 미리 정의할 수 있습니다. ABP의 기본 설치에는 세 가지 미리 정의된 프로필이 포함되어 있습니다.

- `1-Small`
- `2-Medium`
- `3-Large`

지원되는 모든 컴퓨팅 리소스에 컴퓨팅 프로필을 적용할 수 있습니다.

- [지원되는 클라우드 제공업체](https://docs.ABP.com/or/docs/index.html#supported-cloud-providers_provisioning)
- [지원되는 가상화 인프라](https://docs.ABP.com/or/docs/index.html#supported-virtualization-infrastructure_provisioning)

***절차***

1. ABP 관리 UI에서 **인프라** > 컴퓨트 프로파일로 이동하고 **컴퓨트 프로파일 생성**을 클릭합니다.
2. **이름** 필드에 프로필의 이름을 입력합니다.
3. **Submit(제출**)을 클릭합니다. 컴퓨팅 프로필의 이름과 함께 새 창이 열립니다.
4. 새 창에서 각 컴퓨팅 리소스의 이름을 클릭하고 이 컴퓨팅 프로필에 대해 설정할 특성을 편집합니다.

## **호스트에 대한 기본 암호화된 루트 암호 설정**

프로비저닝하는 호스트에 대해 일반 텍스트 기본 루트 암호를 설정하지 않으려면 암호화된 기본 암호를 사용할 수 있습니다.

기본 루트 암호는 호스트 그룹에 의해 상속될 수 있으며 결과적으로 해당 그룹의 호스트에 의해 상속될 수 있습니다.

암호를 변경하고 암호를 상속하는 그룹의 호스트를 다시 프로비저닝하면 호스트에서 암호를 덮어씁니다.

***절차***

1. 암호화된 암호를 생성합니다.
    
    `# python -c 'import crypt,getpass;pw=getpass.getpass(); print(crypt.crypt(pw)) if (pw==getpass.getpass("Confirm: ")) else exit()'`
    
2. 나중에 사용할 수 있도록 암호를 복사합니다.
3. ABP 관리 UI에서 > **설정** **관리**로 이동합니다.
4. **설정** 페이지에서 **프로비저닝** 탭을 선택합니다.
5. Name(**이름**) 열에서 **Root password(루트 암호**)로 이동하고 **Click to edit(편집하려면 클릭)를** 클릭합니다.
6. 암호화된 암호를 붙여넣고 **Save(저장**)를 클릭합니다.

## **noVNC를 사용하여 가상 머신에 액세스**

브라우저를 사용하여 ABP에서 만든 VM의 VNC 콘솔에 액세스할 수 있습니다.

ABP는 다음 가상화 플랫폼에서 noVNC 사용을 지원합니다.

- VM웨어
- 리비르트
- oVirt (영문)

***필수 구성 요소***

- ABP에서 만든 가상 머신이 있어야 합니다.
- 기존 가상 머신의 경우 **계산 리소스** 설정의 **디스플레이 유형**이 **VNC**인지 확인합니다.
- Katello 루트 CA 인증서를 ABP 서버로 가져와야 합니다. 브라우저에 보안 예외를 추가하는 것만으로는 noVNC를 사용할 수 없습니다. 자세한 내용은 *ABP 관리*의 [Katello 루트 CA 인증서 설치를](https://docs.ABP.com/or/docs/sources/guides/administering_ABP.html#Importing_the_Katello_Root_CA_Certificate_admin) 참조하십시오.

***절차***

1. VM 호스트 시스템에서 포트 5900 - 5930에서 VNC 서비스를 허용하도록 방화벽을 구성합니다.
    - 다음 명령이 있는 운영 체제의 경우:`iptables`

`# iptables -A INPUT -p tcp --dport 5900:5930 -j ACCEPT
# service iptables save`

- 서비스가 있는 운영 체제의 경우:`firewalld`
    
    `# firewall-cmd --add-port=5900-5930/tcp
    # firewall-cmd --add-port=5900-5930/tcp --permanent`
    
    + . ABP 관리 UI에서 **인프라** > 계산 리소스로 이동하고 **계산 리소스**의 이름을 선택합니다. . **Virtual Machines(가상 시스템**) 탭에서 VM 호스트의 이름을 선택합니다. 컴퓨터의 전원이 켜져 있는지 확인한 다음 Console(**콘솔**)을 선택합니다.
    

## **호스트 매개변수 계층 구조**

호스트를 프로비저닝할 때 호스트 매개 변수에 액세스할 수 있습니다. 호스트는 다음 위치에서 우선 순위가 높아지는 순서대로 매개 변수를 상속합니다.

| 매개 변수 수준 | ABP 관리 UI에서 설정 |
| --- | --- |
| 전역적으로 정의된 매개 변수 | > 전역 매개 변수 구성 |
| 조직 수준 매개 변수 | > 조직 관리 |
| 위치 수준 매개변수 | > 위치 관리 |
| 도메인 수준 매개 변수 | 인프라 > 도메인 |
| 서브넷 수준 매개 변수 | 인프라 > 서브넷 |
| 운영 체제 수준 매개 변수 | 운영 체제> 호스트 |
| 호스트 그룹 수준 매개 변수 | > 호스트 그룹 구성 |
| 호스트 매개 변수 | 호스트 > 모든 호스트 |

|  | 이 페이지의 텍스트와 삽화는 https://creativecommons.org/licenses/by-sa/3.0/("CC-BY-SA") 라이선스에 따라 https://atix.de/의 라이선스를 받았습니다. 이 페이지에는 동일한 https://github.com/theforeman/foreman-documentation/blob/master/guides/LICENSE를 사용하는 https://github.com/theforeman/foreman-documentation 텍스트도 포함되어 있습니다. |
| --- | --- |