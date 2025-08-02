먼저 아래 코드는 Player의 Stat만을 관리하기 위한 클래스를 구현을 했다
```#pragma once
#include "Util.h"
#include "SFML/Graphics.hpp"




// 현재 혹시 몰라서 남겨놓은 상태
enum class StatType
{
	MAXHP,          //최대체력
	DAMAGE,         //대미지
	ATTACKSPEED,    //공격속도
	DEFENSE,        //방어력
	CRITICAL,       //치명타율
	MOVESPEED,      //이동속도
	ATTACKRANGE,    //사정거리
	DEFAULT,        //초기화용 디폴트
};



class PlayerStats
{
public:
	// 기본 능력치
	int maxHp;          // 최대체력
	int currentHp;      // 현재체력
	int damage;         // 대미지
	float attackSpeed;  // 공격속도
	int defense;        // 방어력
	float critical;     // 치명타율
	int moveSpeed;      // 추가 이동속도

	sf::Vector2f attackRange;    // 사정거리

	int level;          // 레벨
	int exp;            // 목표경험치
	int currentExp;     // 현재경험치

	float baseAttackSpeed;		// 기본 공격속도
	float totalAttackSpeed;				// 모든 공격속도 백분율보너스 합계
public:
	struct StatOption           //선택지 옵션 구조체
	{
		wstring name;
		StatType type = StatType::DEFAULT;
		float amount = 0;
		wstring Grade;
	};
	const vector<StatOption> options = {
		{L"체력 +10",StatType::MAXHP,10.f,L"C"},
		{L"체력 +20",StatType::MAXHP,20.f,L"B"},
		{L"체력 +30",StatType::MAXHP,30.f,L"A"},
		{L"공격력 +1",StatType::DAMAGE,1.f,L"C"},
		{L"공격력 +2",StatType::DAMAGE,2.f,L"B"},
		{L"공격력 +3",StatType::DAMAGE,3.f,L"A"},
		{L"공격속도 +7%",StatType::ATTACKSPEED,0.07f,L"C"},
		{L"공격속도 +10%",StatType::ATTACKSPEED,0.1f,L"B"},
		{L"공격속도 +15%",StatType::ATTACKSPEED,0.15f,L"A"},
		{L"방어력 +2",StatType::DEFENSE,2.f,L"C"},
		{L"방어력 +3",StatType::DEFENSE,3.f,L"B"},
		{L"방어력 +5",StatType::DEFENSE,5.f,L"A"},
		{L"치명타율 +3%",StatType::CRITICAL,0.03f,L"C"},
		{L"치명타율 +5%",StatType::CRITICAL,0.05f,L"B"},
		{L"치명타율 +7%",StatType::CRITICAL,0.07f,L"A"},
		{L"이동속도 +5%",StatType::MOVESPEED,0.05f,L"C"},
		{L"이동속도 +7%",StatType::MOVESPEED,0.07f,L"B"},
		{L"이동속도 +10%",StatType::MOVESPEED,0.1f,L"A"},
		// 추후 사정거리 추가해야함.

	};  // 위 선택지 내용 담아둘 컨테이너

public:
	vector<StatOption> GetRandomChoices(const vector<StatOption>& pool, int count = 3);

	// PlayerStats.h 안에 추가
	const vector<StatOption>& GetStatPool() const { return options; }

	// 필요하다 생각되면 private로 빼도됨
	PlayerStats();
	~PlayerStats();

	// 레벨 관련

	void GainExp();           // 경험치획득
	void LevelUp();                     // 레벨 업

	// 스탯 적용 함수
	void ApplyStat(StatOption option);

	// 현재 스탯 상태 출력 or UI용 getter
	const int& GetLevel() const;


	// 공속 관련 함수
	void CalculateFinalAttackSpeed();	// 모든 스탯 변화 시 호출해서 최종 공격 속도 갱신 함수
	float GetFinalAttackCooldown() const; // 최종적으로 계산된 공격 쿨타임 반환(Player 클래스에서 사용할 예정)
	float GetAttackSpeedPercentageBonus() const { return totalAttackSpeed; }

	void Reset(); // 플레이어 상태 초기화 함수
};

```



> 지금 생각해본다면 위 클래스에서 저렇게 초기화 시키고 
스탯을 섞고 적용하고 이걸 여기다가 하는 것이 맞나?? 라는 생각이 문득 들기는 한다

그리고 아직 자료구조에 대해서 미숙해서 인지 vector 를 자연스레 쓰긴 했는데 나름 이유가 있긴했다
일단 vector의 최대 장점은 원하는 index에 직접 접근이 가능 하다는 점을 생각했다

왜냐면 UI에서 이 클래스로 접근 해서 GetRandomChoice라는 함수를 통해 섞인 스탯을 index로 접근 쉽게 하려고 했다보니
vector를 사용하게 되었다


1. 먼저 const vector<StatOption> options 이것을 변수에 값 복사를 한 뒤 shuffle 함수를 써서 섞고 
resize 해서 0,1,2 인덱스만 남기고 다 삭제하는 식으로 random한 option을 return 하는 것으로 끝이난다.

> 이것도 마찬가지로 지금 생각하면 계속 값 복사 하고 삭제하고 return하고 이러면 만약 option의 내용물이 점점 늘어나서 용량이 커지면
큰 용량이 자꾸 값 복사가 일어나면서 컴파일에서 속도가 느려지거나 하는 현상이 반드시 발생할 것이란 걸 깨달았다.

> 그리고 또 생각해보면 resize해서 줄여서 반환 할 필요 없이 그냥 3개만 쓰는 거면 호출 할때마다 한번만 shuffle 하고
UI자체에서 Option에 인덱스로 쉽게 접근 할 수 있으니 option[0],option[1],option[2] 이렇게 세개만 썼어도 됐다 ㅋㅋㅋㅋㅋㅋㅋ

* * 역시 프로젝트를 해보고 나니 내 코드에 문제점이 보인다는 것 자체가 내가 발전할 수 있겠다는 것이라는 거에 긍정적으로 생각하는 중이다


아래는 CPP 내용이다.
```
#include "PlayerStats.h"
#include <algorithm>
#include <random>
#include "Stage.h"

vector<PlayerStats::StatOption> PlayerStats::GetRandomChoices(const vector<StatOption>& pool, int count)
{
	vector<StatOption> temp = pool;
	shuffle(temp.begin(), temp.end(), mt19937{ random_device{}() });
	temp.resize(count);

	// stat구조체의 정보들을 담은 자료구조를 복사해서
	// 배열 순서를 shuffle 시켜서
	// resize를 통해 앞 열 3개만 남겨놓기
	return temp;
}


void PlayerStats::GainExp()
{
	currentExp = Stage::killCount;
	//currentExp ++;  // Stage::killCount는 현재 스테이지에서 처치한 적의 수
	//cout << "CurrenExp : " << currentExp << endl;
	if (Stage::killCount >= exp) LevelUp();   // 경험치가 다차면 레벨업
}

void PlayerStats::LevelUp()
{
	level++;
	currentExp = 0;
	Stage::killCount = 0;  // 0으로 다시 초기화
	exp = exp + exp;
	cout  << level << "레벨이 되었습니다 !!!" << endl;     //작동 확인 용 추후 삭제바람.


	// 레벨업 시 PlayerStats::CalculateFinalAttackSpeed()가 호출될 필요는 없을 듯?
	// 왜냐면 뭐 레벨업 할때 스탯 증가 같은걸 할 예정이라면 필요한데 안할 거 같아서...?
	// 
	// 뭐 만약 추가를 한다면 아래와 같이 작성할 것 미래의 김동민이여
	// 
	// 예를 들어, 레벨업 시 "공격 속도 1% 증가" 스탯을 자동으로 받는 경우:
	// PlayerStats::StatOption levelUpASBonus;
	// levelUpASBonus.type = StatType::ATTACKSPEED;
	// levelUpASBonus.amount = 0.01f; // 1% 증가
	// m_stats.ApplyStat(levelUpASBonus);
}

void PlayerStats::ApplyStat(StatOption option)
{
	switch (option.type)
	{
	case StatType::MAXHP:			maxHp += option.amount; break;
	case StatType::DAMAGE:			damage += option.amount; break;
	case StatType::ATTACKSPEED:		attackSpeed += option.amount; break;
	case StatType::DEFENSE:			defense += option.amount; break;
	case StatType::CRITICAL:		critical += option.amount; break;
	case StatType::MOVESPEED:		moveSpeed += option.amount; break;
	case StatType::ATTACKRANGE:		break; // 이건 나중에 생각하자.
	case StatType::DEFAULT:			break;
	}
	
	if (option.type == StatType::ATTACKSPEED)
	{
		CalculateFinalAttackSpeed();
	}
}

const int& PlayerStats::GetLevel() const
{
	return level;
}

void PlayerStats::CalculateFinalAttackSpeed()
{
	// 공식 이해를 위한 주석입니다.
	// APS == Attack Per Second 
	// FinalAPS = BaseAPS * ( 1 + TotalAttackSpeed / 100.0f)

	float finalAPS = baseAttackSpeed * (1.0f + totalAttackSpeed / 100.0f);

	attackSpeed = finalAPS;
}

float PlayerStats::GetFinalAttackCooldown() const
{
	// 최종 APS가 0보다 클 때만
	// 즉 안전장치
	if (attackSpeed > 0)
	{
		return 1.0f / attackSpeed;
	}
	return 99999.0f; // 공격 불가 또는 매우 긴 쿨타임.
}

void PlayerStats::Reset()
{
	maxHp = 100;
	currentHp = 100;		// 플레이어 기본 체력 
	damage = 5;
	attackSpeed = 1.0f;
	defense = 0;
	critical = 0.0f;
	moveSpeed = 1.0f;
	attackRange = { 4.0f, 4.0f };
	level = 1;
	exp = 50;
	currentExp = 0;

	baseAttackSpeed = 1.0f;			//기본 공속 상태
	totalAttackSpeed = 0.0f;		//추가 공속이라 없는 상태
}

PlayerStats::PlayerStats()
{
	maxHp = 100;
	currentHp = 100;		// 플레이어 기본 체력 
	damage = 5;
	attackSpeed = 1.0f;
	defense = 0;
	critical = 0.0f;
	moveSpeed = 1.0f;
	attackRange = { 4.0f, 4.0f };
	level = 1;
	exp = 50;
	currentExp = 0;

	baseAttackSpeed = 1.0f;			//기본 공속 상태
	totalAttackSpeed = 0.0f;		//추가 공속이라 없는 상태
}

PlayerStats::~PlayerStats()
{
	//딱히 할 게 있나? 싶은 데 고민 좀
}
```

* * * 뭔가 생성자를 쓰고 나서 소멸자를 해보려하니 마땅히 할 게 없더라
그래서 오히려 더 불안했다ㅋㅋㅋㅋㅋㅋ 

어... 뭔가..... 소멸자안에 내용이 없다고...?
이상한데???? 하는 느낌이 강했었다

위화감.. 있어야 할 것이 없는....

근데 그게 정상인....
ㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋ

그래서 뭐 그랬다~ 정도

> 이제 여기서 보면 확실한 건 나의 매개변수 활용법이 많이 늘었다고 개인적으로 느꼈다
평소 같았으면 함수 만들 때 아... 어떻게 하지? 어떻게 정보를 가져오지?
에라 모르겠다 그냥 포인터 만들어! 생성해 ! If(뭐시기 !=nullptr) 뭐시기는 뉴 뭐시기 
ㅋㅋㅋㅋㅋㅋㅋ
이랬는데 
클래스의 관계를 깨닫고 has a 관계를 알게 되고 정보를 '넘겨준다' 라는 개념을 처음 이해한거 같다

진짜 이걸 깨달은 나 자신 대단해 ㅎㅎㅎ

// 요까지가 8월 2일 작성 내용

