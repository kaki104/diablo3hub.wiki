### 1. 자료 참고(영문)
* <https://dev.battle.net/io-docs> 

### 2. 캐릭터 배경 이미지
* ex) 한국 마법사 남자  
<http://kr.battle.net/d3/static/images/profile/hero/paperdoll/wizard-male.jpg>
* ex) 유럽 데몬헌터 여자  
<http://eu.battle.net/d3/static/images/profile/hero/paperdoll/demon-hunter-female.jpg>

### 3. 아이콘 이미지
* 기본 경로(타입+사이즈+파일명)  
<http://media.blizzard.com/d3/icons/[type]/[size]/[icon].png> 

### 4. 값
| 항목 |        값     | 비고 |
|------|---------------|-----|
| type | items, skills | 스킬인지 구분 |
| Items <size> | small, large | 아이템인 경우 size에 입력되는 내용아이템인지 |
| skills <size> | 21, 42, 64 | 스킬인 경우 size에 입력되는 내용 |
| icon | "icon" : "wizard_electrocute" | HeroProfile 서비스 조회를 통해서 반환된 아이템이나 스킬의 icon 이름 |
* ex) 스킬 감전  
<http://media.blizzard.com/d3/icons/skills/64/wizard_electrocute.png>
* ex) 스킬 패시브 마비  
<http://media.blizzard.com/d3/icons/skills/64/wizard_passive_paralysis.png>
* ex) 앙심의 칼 - 작은이미지, 큰이미지
* <http://media.blizzard.com/d3/icons/items/small/p4_unique_sword_1h_01_demonhunter_male.png>
* <http://media.blizzard.com/d3/icons/items/large/p4_unique_sword_1h_01_demonhunter_male.png>

