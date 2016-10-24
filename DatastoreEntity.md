<!--- 엔티티를 정의하는 방법 설명 --->

이 문서에서는 데이터베이스 요소인 엔티티에 대한 구현 설명, 참조와 관리 방식, 새 엔티티를 추가하거나 변경할 때 관련된 코드 부분을 설명합니다.


# 엔티티 목록 

GWT RPC 제약 때문에 서버와 클라이언트 엔티티를 따로 정의해서 씁니다. 로컬(클라이언트) 엔티티는 서버쪽 데이터스토어 엔티티 이름에 Entity가 붙습니다. (스토리 시간은 예외)

 * `Story, StoryEntity` : 스토리 개요, 담화시간(duration)
 * `StoryTime, StoryTimePoint` : 스토리 시간과 시점 애노테이션 (미완성)

스토리 내용을 구성하는 다음 요소들은 로컬 엔티티의 경우 `LocalEntity`를 상속받아서 씁니다.

 * `Character, CharacterEntity`
 * `Event, EventEntity`
 * `EventRelation, EventRelationEntity` : 이벤트 연결 요소 (인과관계 등)
 * `Information, InformationEntity`
 * `Knowledge, KnowledgeEntity`
 * `Perception, PerceptionEntity`
 * `Support, ImpactEntity` : ~~이름을 바꿔야하는데.. (=.=)~~

자세한 내용은 루시드차트의 E-R 다이어그램을 참조하세요.


# 기본 정책 

코드를 간결하게 쓰기 위해 generic 문법을 최대한 활용하고, 엔티티 팩토리를 통한 객체 관리, 서비스 방식과 위치를 단일화하여 최소화하는 방식을 기본으로 합니다.

## 로컬 캐시 

데이터스토어 엔티티를 처음 스토리를 열 때 모두 내려받아서 클라이언트에서 쓰는 로컬 엔티티 형태로 저장해 두고, 이후 작업도 클라이언트에는 이 저장된 자료를 바탕으로 합니다. 
그러므로 새로운 엔티티가 필요할 때 로컬에서 미리 만들어서 테스트하고 나중에 서버 엔티티에 추가하는 방식으로 작업이 가능합니다.

로컬 캐시는 `client.entity.Localcache`로 정적(static) 선언되어 있어서 어디에서나 참조할 수 있습니다. 엔티티 객체를 하나씩 얻는 `LocalCache.get()`, 종류별로 배열로 한꺼번에 얻는 `LocalCache.entities()`를 주로 씁니다. 코드를 간결하게 하기 이해 `EventEntity.class` 식으로 런타임 클래스를 넘겨줍니다.


## 객체 생성 

서비스가 정상적으로 작동할 때, 모든 스토리 구성요소가 데이터베이스에 저장되어야 하므로, 클라이언트 화면 단에서 새로 만드는 것은 모두 서버에서 생성을 요청하고 로컬 엔티티로 내려받습니다. 이것은 데이터스토어 ID를 받아오기 위해서입니다.

로컬 엔티티는 클라이언트 패키지에 속하지만 클라이언트 코드에서 직접 생성하지 못하도록 protected 생성자를 가집니다. 

서버 패키지의 엔티티 팩토리는 클라이언트 엔티티를 생성하고, 서버 엔티티와 짝을 이뤄서 사용자 작업 내용이 반영된 클라이언트 엔티티를 받아서 서버 엔티티를 갱신하는 등의 일을 합니다.


## 수정과 삭제 

데이터스토어 엔티티를 불러오는 것은 처음 스토리를 열 때 한꺼번에 하지만, 저장과 삭제는 빈번히 일어나므로 몰아서 처리하기 위한 버퍼를 둡니다.
데이터스토어에서 엔티티 종류별로 한꺼번에 처리하는 것이 가능하므로 `client.RequestEntityBuffer` 버퍼에서도 엔티티 종류별로 담아두었다가 처리 요청을 합니다. 

현재는 저장하는 것은 탭을 이동할 때, 삭제는 명령을 내린 즉시 서비스 요청을 하고 있습니다. (두 경우 모두 개선이 필요합니다.)


## 서비스 호출 방식 

서블릿 구조에서 서비스 명세는 `client.StoryService` 인터페이스에 적어 두면, `client.StoryServiceAsync`가 자동 생성되어 클라이언트 코드에서 비동기식 호출을 위해 불러 쓰고, `server.StoryServiceImpl`에서 `StoryService`를 구현하게 되어 있습니다. 
기본적으로 서비스 요청은 클라이언트 엔트리 포인트인 `StoryApp`에서 하도록 합니다. 그러나 객체 생성 요청은 각 화면에서 직접 합니다. (이를 위해 해당 클래스들은 생성자에서 `StoryServiceAsync` 객체를 넘겨 받습니다.)

`StoryApp의 loadEntity(), saveEntities(), deleteEntities()`를 통해 데이터스토어 서비스를 부르는데, 비동기식 서비스를 동기화하기 위하여 요청하는 엔티티를 종류별로 서비스를 부르고 응답이 오면 다음 종류를 처리하는 방식으로 하고 있습니다. 

`loadEntity()`는 `StoryOverview`에서 스토리를 선택했을 때, `StoryApp`으로 사용자 정의 이벤트 `StoryChangedEvent`를 발생시켜서 `StoryApp`에서 처리하게 합니다.

`saveEntities()`와 `deleteEntities()`는 사용자 입력 화면들을 위해 구현된 `AbstractStoryPanel` 추상 클래스에서 `StoryApp`으로 `DataSaveEvent`를 자동으로 보내서 `StoryApp`에서 처리하도록 합니다.


# 엔티티 정의하기 

데이터베이스 구성요소는 데이터스토어 엔티티(서버)와 로컬 엔티티(클라이언트)가 짝을 이루고 있습니다. 

로컬 엔티티는 client.entity 패키지에 있는데, `LocalEntity` 추상 클래스를 상속받아서 씁니다. 기본적으로 데이터스토어 엔티티 필드에 대응하는 속성값들이 있고, 클라이언트에서 활용하는 부가 메쏘드가 정의됩니다. (ID는 데이터스토어에 저장할 때 자동으로 받아오므로 로컬 엔티티에서는 읽기만 합니다.)

데이터스토어 엔티티는 server.entity 패키지에 있고, Objectify의 @Entity 애노테이션을 붙여서 정의합니다. 그리고 `Key<Story>` 부모 속성을 붙여줍니다.

Objectify(아마도 데이터스토어 자체)에서는 속성을 추가하더라도 새 속성값만 빈 채로 이전에 저장한 엔티티를 별 무리 없이 불러올 수 있습니다.

엔티티를 새로 추가하면 객체 생성을 위한 팩토리 코드를 서버와 클라이언트 패키지에 모두 추가해야 합니다. 
그리고 서버 단에서 객체를 생성해서 클라이언트로 보내줘야 하므로 해당 서비스를 만들어야 하고, 클라이언트에서 사용하는 로컬 캐시와 데이터스토어 서비스 요청을 위한 버퍼 등에 필요한 코드를 추가해야 합니다.

 * 클라이언트 엔티티 생성
  * `client.entity` 패키지에 `LocalEntity`를 상속한 엔티티 클래스 정의
  * `client.entity.EntityFactory`에 객체 생성 코드 추가
  * `client.entity.LocalCache`에 필요시 삭제 등 객체 특화 코드 추가
  * `client.RequestEntityBuffer`에 객체 등록, 저장 및 삭제 순서 추가
  * `client.DataSaveEvent`에 상수 정의 항목 추가

 * 서비스 추가
  * `client.StoryService`에 객체 생성과 필요한 서비스 추가
  * 관련 화면 등 클라이언트 패키지 추가 작업
  * `server.StoryServiceImpl`에 추가한 서비스 메쏘드 추가

 * 서버 엔티티 생성
  * `server.entity` 패키지에 @Entity 클래스 정의
  * `server.entity.EntityFactory.java` 파일에 `FactoryEntity<D,E>`를 구현한 엔티티 팩토리 만들기 (클라이언트 엔티티 생성, 서버 엔티티 갱신 담당)
  * `server.entity.EntityFactory.update()` 메쏘드에 갱신 항목 추가
  * `server.OfyService` 스태틱 생성자에 엔티티 클래스 등록 (중요!)