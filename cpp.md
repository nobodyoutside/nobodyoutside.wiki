# 언리얼 cpp 기본  정보


헤더 파일과 소스 파일

헤더는 클래스 선언, 클래스에 속하는 변수와 함수의 원형을 선언하는 용도


소스파일 예시
```cpp
// Fill out your copyright notice in the Description page of Project Settings.


#include "MyActor3.h"

// Sets default values
AMyActor3::AMyActor3()
{
	// 생성자 함수
 	// Set this actor to call Tick() every frame.  You can turn this off to improve performance if you don't need it.
	PrimaryActorTick.bCanEverTick = true;

}

// Called when the game starts or when spawned
void AMyActor3::BeginPlay()
{
	// 게임이 시작될때나 월드에 스폰될때
	Super::BeginPlay();

}

// Called every frame
void AMyActor3::Tick(float DeltaTime)
{
	// DeltaTime 이전 틱에서 지금까지 걸린 시간

	// 매 프레임
	Super::Tick(DeltaTime);

}
```