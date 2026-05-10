#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "Systems/RankSystem.h"
#include "Systems/AlertSystem.h"
#include "MTFCharacter.generated.h"

UENUM(BlueprintType)
enum class EOperatorClass : uint8
{
    Demo      UMETA(DisplayName="Demo Specialist"),
    Medic     UMETA(DisplayName="Medic Specialist"),
    Scout     UMETA(DisplayName="Scout Specialist"),
    Tech      UMETA(DisplayName="Tech Specialist"),
    Heavy     UMETA(DisplayName="Heavy Operator"),
    Stealth   UMETA(DisplayName="Stealth / Alpha-1"),
    Cyborg    UMETA(DisplayName="Tau-5 Samsara"),
    Military  UMETA(DisplayName="Nu-7 Hammer Down")
};

USTRUCT(BlueprintType)
struct FVitalStats
{
    GENERATED_BODY()
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float Health        = 100.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float MaxHealth     = 100.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float Armor         = 0.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float MaxArmor      = 100.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float Stamina       = 100.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float MaxStamina    = 100.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float OxygenLevel   = 100.f; // vs SCP-911 toxic atm
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool  bIsInfected   = false; // SCP-049 / SCP-008
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float InfectionTimer= 0.f;
};

UCLASS()
class CONTAINMENTPROTOCOL_API AMTFCharacter : public ACharacter
{
    GENERATED_BODY()

public:
    AMTFCharacter();

protected:
    virtual void BeginPlay() override;
    virtual void Tick(float DeltaTime) override;
    virtual void SetupPlayerInputComponent(class UInputComponent* Input) override;

    // ── Vitals ──────────────────────────────────────────────────────────
    UPROPERTY(Replicated, BlueprintReadWrite, Category="Vitals")
    FVitalStats Vitals;

    // ── Rank & Class ────────────────────────────────────────────────────
    UPROPERTY(Replicated, BlueprintReadWrite, Category="Rank")
    EMTFRank CurrentRank = EMTFRank::Private;

    UPROPERTY(Replicated, BlueprintReadWrite, Category="Rank")
    EOperatorClass OperatorClass = EOperatorClass::Heavy;

    UPROPERTY(Replicated, BlueprintReadWrite, Category="Rank")
    int32 XP = 0;

    UPROPERTY(Replicated, BlueprintReadWrite, Category="Rank")
    int32 ClearanceLevel = 1;

    // ── Weapons ─────────────────────────────────────────────────────────
    UPROPERTY(Replicated, BlueprintReadWrite, Category="Weapons")
    class AWeaponBase* PrimaryWeapon;

    UPROPERTY(Replicated, BlueprintReadWrite, Category="Weapons")
    class AWeaponBase* SecondaryWeapon;

    UPROPERTY(Replicated, BlueprintReadWrite, Category="Weapons")
    class AWeaponBase* ActiveWeapon;

    // ── Abilities ───────────────────────────────────────────────────────
    UPROPERTY(BlueprintReadWrite, Category="Abilities")
    bool bGhostCloakActive   = false;

    UPROPERTY(BlueprintReadWrite, Category="Abilities")
    float GhostCloakDuration = 8.f;

    UPROPERTY(BlueprintReadWrite, Category="Abilities")
    float GhostCloakCooldown = 0.f;

    UPROPERTY(BlueprintReadWrite, Category="Abilities")
    bool bHazmatActive       = false;   // protection vs SCP-911 toxic atmosphere

    UPROPERTY(BlueprintReadWrite, Category="Abilities")
    bool bIsTau5             = false;   // enables respawn mechanic
    
    UPROPERTY(BlueprintReadWrite, Category="Abilities")
    int32 Tau5RespawnCooldown= 30;

    // ── Movement ────────────────────────────────────────────────────────
    UPROPERTY(BlueprintReadWrite, Category="Movement")
    bool bIsSprinting        = false;

    UPROPERTY(BlueprintReadWrite, Category="Movement")
    bool bIsCrouching        = false;

    UPROPERTY(BlueprintReadWrite, Category="Movement")
    bool bIsADS              = false; // Aim Down Sights

    UPROPERTY(EditDefaultsOnly, Category="Movement")
    float WalkSpeed          = 400.f;

    UPROPERTY(EditDefaultsOnly, Category="Movement")
    float SprintSpeed        = 700.f;

    UPROPERTY(EditDefaultsOnly, Category="Movement")
    float CrouchSpeed        = 200.f;

    // ── Blink System (for SCP-173) ──────────────────────────────────────
    UPROPERTY(BlueprintReadWrite, Category="SCP-173")
    float BlinkMeter         = 100.f;   // drains over time; 0 = forced blink
    bool  bIsBlinking        = false;
    float BlinkDrainRate     = 5.f;     // per second

    // ── Containment Equipment ───────────────────────────────────────────
    UPROPERTY(BlueprintReadWrite, Category="Equipment")
    int32 FoamCanisters      = 0;
    UPROPERTY(BlueprintReadWrite, Category="Equipment")
    int32 EMPGrenades        = 0;
    UPROPERTY(BlueprintReadWrite, Category="Equipment")
    int32 ContainmentNets    = 0;
    UPROPERTY(BlueprintReadWrite, Category="Equipment")
    bool  bHasAnomalyScanner = false;

    // ── Drowsiness (SCP-966) ────────────────────────────────────────────
    UPROPERTY(BlueprintReadWrite, Category="SCP-966")
    float DrowsinessLevel    = 0.f;

    // ── Camera ──────────────────────────────────────────────────────────
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category="Camera")
    class UCameraComponent* FPSCamera;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category="Camera")
    class USpringArmComponent* SpringArm;

public:
    // ── Input handlers ──────────────────────────────────────────────────
    void MoveForward(float Value);
    void MoveRight(float Value);
    void Turn(float Value);
    void LookUp(float Value);
    void StartSprint();
    void StopSprint();
    void StartCrouch();
    void StopCrouch();
    void StartADS();
    void StopADS();
    void FireWeapon();
    void StopFireWeapon();
    void Reload();
    void SwapWeapon();
    void ThrowGrenade();
    void UseEquipment();
    void ActivateGhostCloak();
    void ActivateMedKit();
    void Interact();
    void Blink(); // Forced or voluntary blink

    // ── Damage / Death ──────────────────────────────────────────────────
    UFUNCTION(BlueprintCallable)
    virtual float TakeDamage(float Damage, FDamageEvent const& DmgEvent,
                             AController* Instigator, AActor* DamageCauser) override;

    UFUNCTION(BlueprintCallable)
    void ApplyInfection(float InfectionStrength);

    UFUNCTION(BlueprintCallable)
    void ApplyOxygenDrain(float DrainRate);

    UFUNCTION(BlueprintCallable)
    void ApplyDrowsiness(float Amount);

    UFUNCTION(BlueprintCallable)
    void HealPlayer(float Amount);

    UFUNCTION(BlueprintCallable)
    void RestoreArmor(float Amount);

    UFUNCTION(NetMulticast, Reliable)
    void Multicast_Die();

    UFUNCTION(Server, Reliable)
    void Server_Respawn(); // Tau-5 only

    // ── XP / Rank ───────────────────────────────────────────────────────
    UFUNCTION(BlueprintCallable)
    void AddXP(int32 Amount);

    UFUNCTION(BlueprintCallable)
    void CheckRankUp();

    UFUNCTION(BlueprintCallable)
    bool HasClearance(int32 RequiredLevel) const;

    // ── Getters ─────────────────────────────────────────────────────────
    UFUNCTION(BlueprintPure) float GetHealth()      const { return Vitals.Health; }
    UFUNCTION(BlueprintPure) float GetArmor()       const { return Vitals.Armor; }
    UFUNCTION(BlueprintPure) float GetBlinkMeter()  const { return BlinkMeter; }
    UFUNCTION(BlueprintPure) bool  IsAlpha1()       const { return OperatorClass == EOperatorClass::Stealth; }
    UFUNCTION(BlueprintPure) bool  IsTau5()         const { return bIsTau5; }
    UFUNCTION(BlueprintPure) EMTFRank GetRank()     const { return CurrentRank; }

private:
    void TickBlinkMeter(float DeltaTime);
    void TickInfection(float DeltaTime);
    void TickOxygen(float DeltaTime);
    void TickDrowsiness(float DeltaTime);
    void TickStamina(float DeltaTime);
    void TickGhostCloak(float DeltaTime);
    bool bIsDead = false;
    FTimerHandle Tau5RespawnTimer;
    FTimerHandle BlinkForcedTimer;
};
#include "Player/MTFCharacter.h"
#include "Weapons/WeaponBase.h"
#include "Systems/RankSystem.h"
#include "Systems/AlertSystem.h"
#include "Camera/CameraComponent.h"
#include "GameFramework/SpringArmComponent.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "Net/UnrealNetwork.h"
#include "Kismet/GameplayStatics.h"

AMTFCharacter::AMTFCharacter()
{
    PrimaryActorTick.bCanEverTick = true;
    bReplicates = true;

    SpringArm = CreateDefaultSubobject<USpringArmComponent>(TEXT("SpringArm"));
    SpringArm->SetupAttachment(RootComponent);
    SpringArm->bUsePawnControlRotation = true;

    FPSCamera = CreateDefaultSubobject<UCameraComponent>(TEXT("FPSCamera"));
    FPSCamera->SetupAttachment(SpringArm);

    GetCharacterMovement()->MaxWalkSpeed = WalkSpeed;
    GetCharacterMovement()->NavAgentProps.bCanCrouch = true;
}

void AMTFCharacter::BeginPlay()
{
    Super::BeginPlay();
}

void AMTFCharacter::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    TickBlinkMeter(DeltaTime);
    TickInfection(DeltaTime);
    TickOxygen(DeltaTime);
    TickDrowsiness(DeltaTime);
    TickStamina(DeltaTime);
    TickGhostCloak(DeltaTime);
}

void AMTFCharacter::SetupPlayerInputComponent(UInputComponent* Input)
{
    Super::SetupPlayerInputComponent(Input);
    Input->BindAxis("MoveForward",  this, &AMTFCharacter::MoveForward);
    Input->BindAxis("MoveRight",    this, &AMTFCharacter::MoveRight);
    Input->BindAxis("Turn",         this, &AMTFCharacter::Turn);
    Input->BindAxis("LookUp",       this, &AMTFCharacter::LookUp);
    Input->BindAction("Sprint",     IE_Pressed,  this, &AMTFCharacter::StartSprint);
    Input->BindAction("Sprint",     IE_Released, this, &AMTFCharacter::StopSprint);
    Input->BindAction("Crouch",     IE_Pressed,  this, &AMTFCharacter::StartCrouch);
    Input->BindAction("Crouch",     IE_Released, this, &AMTFCharacter::StopCrouch);
    Input->BindAction("ADS",        IE_Pressed,  this, &AMTFCharacter::StartADS);
    Input->BindAction("ADS",        IE_Released, this, &AMTFCharacter::StopADS);
    Input->BindAction("Fire",       IE_Pressed,  this, &AMTFCharacter::FireWeapon);
    Input->BindAction("Fire",       IE_Released, this, &AMTFCharacter::StopFireWeapon);
    Input->BindAction("Reload",     IE_Pressed,  this, &AMTFCharacter::Reload);
    Input->BindAction("SwapWeapon", IE_Pressed,  this, &AMTFCharacter::SwapWeapon);
    Input->BindAction("Grenade",    IE_Pressed,  this, &AMTFCharacter::ThrowGrenade);
    Input->BindAction("Equipment",  IE_Pressed,  this, &AMTFCharacter::UseEquipment);
    Input->BindAction("Ability",    IE_Pressed,  this, &AMTFCharacter::ActivateGhostCloak);
    Input->BindAction("Interact",   IE_Pressed,  this, &AMTFCharacter::Interact);
    Input->BindAction("Blink",      IE_Pressed,  this, &AMTFCharacter::Blink);
}

// ── Movement ────────────────────────────────────────────────────────────────
void AMTFCharacter::MoveForward(float Value)
{
    if (Value != 0.f)
        AddMovementInput(GetActorForwardVector(), Value);
}
void AMTFCharacter::MoveRight(float Value)
{
    if (Value != 0.f)
        AddMovementInput(GetActorRightVector(), Value);
}
void AMTFCharacter::Turn(float Value)   { AddControllerYawInput(Value); }
void AMTFCharacter::LookUp(float Value) { AddControllerPitchInput(Value); }

void AMTFCharacter::StartSprint()
{
    if (Vitals.Stamina > 0.f && !bIsADS)
    {
        bIsSprinting = true;
        GetCharacterMovement()->MaxWalkSpeed = SprintSpeed;
    }
}
void AMTFCharacter::StopSprint()
{
    bIsSprinting = false;
    GetCharacterMovement()->MaxWalkSpeed = WalkSpeed;
}
void AMTFCharacter::StartCrouch() { bIsCrouching = true;  Crouch(); }
void AMTFCharacter::StopCrouch()  { bIsCrouching = false; UnCrouch(); }
void AMTFCharacter::StartADS()    { bIsADS = true;  StopSprint(); }
void AMTFCharacter::StopADS()     { bIsADS = false; }

// ── Weapon Actions ───────────────────────────────────────────────────────────
void AMTFCharacter::FireWeapon()
{
    if (ActiveWeapon) ActiveWeapon->StartFire();
}
void AMTFCharacter::StopFireWeapon()
{
    if (ActiveWeapon) ActiveWeapon->StopFire();
}
void AMTFCharacter::Reload()
{
    if (ActiveWeapon) ActiveWeapon->Reload();
}
void AMTFCharacter::SwapWeapon()
{
    if (ActiveWeapon == PrimaryWeapon && SecondaryWeapon)
    {
        PrimaryWeapon->SetActorHiddenInGame(true);
        SecondaryWeapon->SetActorHiddenInGame(false);
        ActiveWeapon = SecondaryWeapon;
    }
    else if (PrimaryWeapon)
    {
        SecondaryWeapon->SetActorHiddenInGame(true);
        PrimaryWeapon->SetActorHiddenInGame(false);
        ActiveWeapon = PrimaryWeapon;
    }
}

// ── Blink System (SCP-173) ───────────────────────────────────────────────────
void AMTFCharacter::TickBlinkMeter(float DeltaTime)
{
    BlinkMeter = FMath::Clamp(BlinkMeter - BlinkDrainRate * DeltaTime, 0.f, 100.f);
    if (BlinkMeter <= 0.f)
        Blink(); // forced blink
}
void AMTFCharacter::Blink()
{
    bIsBlinking = true;
    BlinkMeter  = 100.f;
    // Notify SCP-173 AI that this player blinked via event dispatcher
    // Blueprint handles the screen-black flash
    GetWorldTimerManager().SetTimer(BlinkForcedTimer,
        [this](){ bIsBlinking = false; }, 0.15f, false);
}

// ── Infection (SCP-049 / SCP-008) ───────────────────────────────────────────
void AMTFCharacter::ApplyInfection(float Strength)
{
    if (bIsTau5) return; // Tau-5 immune
    Vitals.bIsInfected    = true;
    Vitals.InfectionTimer = 60.f * Strength; // seconds to full reanimation
}
void AMTFCharacter::TickInfection(float DeltaTime)
{
    if (!Vitals.bIsInfected) return;
    Vitals.InfectionTimer -= DeltaTime;
    Vitals.Health         -= 0.5f * DeltaTime; // slow damage
    if (Vitals.InfectionTimer <= 0.f)
    {
        // Trigger reanimation as SCP-049-2
        Multicast_Die();
    }
}

// ── Oxygen / SCP-911 atmosphere ──────────────────────────────────────────────
void AMTFCharacter::ApplyOxygenDrain(float DrainRate)
{
    if (bHazmatActive) return;
    Vitals.OxygenLevel = FMath::Clamp(Vitals.OxygenLevel - DrainRate, 0.f, 100.f);
    if (Vitals.OxygenLevel <= 0.f)
        TakeDamage(5.f, FDamageEvent(), nullptr, nullptr);
}
void AMTFCharacter::TickOxygen(float DeltaTime)
{
    if (!bHazmatActive)
        Vitals.OxygenLevel = FMath::Min(Vitals.OxygenLevel + 2.f * DeltaTime, 100.f);
}

// ── Drowsiness (SCP-966) ─────────────────────────────────────────────────────
void AMTFCharacter::ApplyDrowsiness(float Amount) { DrowsinessLevel = FMath::Min(DrowsinessLevel + Amount, 100.f); }
void AMTFCharacter::TickDrowsiness(float DeltaTime)
{
    if (DrowsinessLevel > 0.f)
        DrowsinessLevel = FMath::Max(DrowsinessLevel - 1.f * DeltaTime, 0.f);
    if (DrowsinessLevel >= 100.f)
        Multicast_Die(); // fell asleep — SCP-966 kills
}

// ── Stamina ──────────────────────────────────────────────────────────────────
void AMTFCharacter::TickStamina(float DeltaTime)
{
    if (bIsSprinting)
        Vitals.Stamina = FMath::Max(Vitals.Stamina - 10.f * DeltaTime, 0.f);
    else
        Vitals.Stamina = FMath::Min(Vitals.Stamina + 5.f * DeltaTime, Vitals.MaxStamina);

    if (Vitals.Stamina <= 0.f) StopSprint();
}

// ── Ghost Cloak (Alpha-1) ────────────────────────────────────────────────────
void AMTFCharacter::ActivateGhostCloak()
{
    if (OperatorClass != EOperatorClass::Stealth) return;
    if (GhostCloakCooldown > 0.f) return;
    bGhostCloakActive  = true;
    GhostCloakCooldown = 30.f;
    SetActorHiddenInGame(true); // full invisibility
    GetWorldTimerManager().SetTimer(FTimerHandle{}, [this](){
        bGhostCloakActive = false;
        SetActorHiddenInGame(false);
    }, GhostCloakDuration, false);
}
void AMTFCharacter::TickGhostCloak(float DeltaTime)
{
    if (GhostCloakCooldown > 0.f) GhostCloakCooldown -= DeltaTime;
}

// ── Damage & Death ───────────────────────────────────────────────────────────
float AMTFCharacter::TakeDamage(float Damage, FDamageEvent const& DmgEvent,
                                 AController* Instigator, AActor* DamageCauser)
{
    if (bIsDead) return 0.f;
    float Remaining = Damage;
    if (Vitals.Armor > 0.f)
    {
        float AbsorbedByArmor = FMath::Min(Vitals.Armor, Remaining * 0.6f);
        Vitals.Armor   -= AbsorbedByArmor;
        Remaining      -= AbsorbedByArmor;
    }
    Vitals.Health = FMath::Clamp(Vitals.Health - Remaining, 0.f, Vitals.MaxHealth);
    if (Vitals.Health <= 0.f) Multicast_Die();
    return Remaining;
}

void AMTFCharacter::HealPlayer(float Amount)
{
    Vitals.Health = FMath::Min(Vitals.Health + Amount, Vitals.MaxHealth);
}
void AMTFCharacter::RestoreArmor(float Amount)
{
    Vitals.Armor = FMath::Min(Vitals.Armor + Amount, Vitals.MaxArmor);
}

void AMTFCharacter::Multicast_Die_Implementation()
{
    if (bIsDead) return;
    bIsDead = true;

    if (bIsTau5)
    {
        // Tau-5: explode, then respawn after delay
        // Spawn explosion effect at location (Blueprint handles VFX)
        GetWorldTimerManager().SetTimer(Tau5RespawnTimer,
            this, &AMTFCharacter::Server_Respawn, Tau5RespawnCooldown, false);
    }
    else
    {
        // Normal death — ragdoll
        GetMesh()->SetSimulatePhysics(true);
        GetCharacterMovement()->DisableMovement();
    }
}

void AMTFCharacter::Server_Respawn_Implementation()
{
    if (!bIsTau5) return;
    bIsDead       = false;
    Vitals.Health = Vitals.MaxHealth;
    // Teleport to nearest respawn point
    TArray<AActor*> RespawnPoints;
    UGameplayStatics::GetAllActorsWithTag(GetWorld(), "RespawnPoint", RespawnPoints);
    if (RespawnPoints.Num() > 0)
    {
        SetActorLocation(RespawnPoints[0]->GetActorLocation());
        GetMesh()->SetSimulatePhysics(false);
        GetCharacterMovement()->SetMovementMode(MOVE_Walking);
    }
}

// ── XP & Rank ────────────────────────────────────────────────────────────────
void AMTFCharacter::AddXP(int32 Amount)
{
    XP += Amount;
    CheckRankUp();
}
void AMTFCharacter::CheckRankUp()
{
    URankSystem* RS = GetWorld()->GetGameInstance()->GetSubsystem<URankSystem>();
    if (RS) RS->CheckRankUp(this, XP, CurrentRank);
}
bool AMTFCharacter::HasClearance(int32 RequiredLevel) const
{
    return ClearanceLevel >= RequiredLevel;
}

// ── Equipment ────────────────────────────────────────────────────────────────
void AMTFCharacter::ThrowGrenade()  { /* Spawn grenade projectile */ }
void AMTFCharacter::UseEquipment()
{
    if (FoamCanisters > 0)
    {
        FoamCanisters--;
        // Spawn containment foam actor at crosshair hit
    }
    else if (EMPGrenades > 0)
    {
        EMPGrenades--;
        // Spawn EMP blast
    }
}
void AMTFCharacter::ActivateMedKit() { HealPlayer(50.f); }
void AMTFCharacter::Interact()
{
    // Line trace forward — interact with doors, containment panels, vehicles, etc.
    FHitResult Hit;
    FVector Start = FPSCamera->GetComponentLocation();
    FVector End   = Start + FPSCamera->GetForwardVector() * 250.f;
    if (GetWorld()->LineTraceSingleByChannel(Hit, Start, End, ECC_Visibility))
    {
        if (Hit.GetActor()) Hit.GetActor()->TakeDamage(0.f, FDamageEvent(), GetController(), this);
    }
}

void AMTFCharacter::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutProps) const
{
    Super::GetLifetimeReplicatedProps(OutProps);
    DOREPLIFETIME(AMTFCharacter, Vitals);
    DOREPLIFETIME(AMTFCharacter, CurrentRank);
    DOREPLIFETIME(AMTFCharacter, OperatorClass);
    DOREPLIFETIME(AMTFCharacter, XP);
    DOREPLIFETIME(AMTFCharacter, PrimaryWeapon);
    DOREPLIFETIME(AMTFCharacter, SecondaryWeapon);
    DOREPLIFETIME(AMTFCharacter, ActiveWeapon);
}
#pragma once
#include "CoreMinimal.h"
#include "Subsystems/GameInstanceSubsystem.h"
#include "RankSystem.generated.h"

UENUM(BlueprintType)
enum class EMTFRank : uint8
{
    // Security
    SecurityRecruit      UMETA(DisplayName="Security Recruit"),
    SecurityGuard        UMETA(DisplayName="Security Guard"),
    SecurityCorporal     UMETA(DisplayName="Security Corporal"),
    SecurityLieutenant   UMETA(DisplayName="Security Lieutenant"),
    SecuritySergeant     UMETA(DisplayName="Security Sergeant"),
    SecurityMajor        UMETA(DisplayName="Security Major"),
    SecurityCaptain      UMETA(DisplayName="Security Captain"),
    SecurityChief        UMETA(DisplayName="Security Chief"),
    // MTF
    Private              UMETA(DisplayName="MTF Private"),
    Corporal             UMETA(DisplayName="MTF Corporal"),
    Sergeant             UMETA(DisplayName="MTF Sergeant"),
    Specialist           UMETA(DisplayName="MTF Specialist"),
    Captain              UMETA(DisplayName="MTF Captain"),
    Commander            UMETA(DisplayName="MTF Commander"),
    // Elite
    Nu7Operator          UMETA(DisplayName="Nu-7 Hammer Down"),
    Alpha1Agent          UMETA(DisplayName="Alpha-1 Red Right Hand"),
    Tau5Soldier          UMETA(DisplayName="Tau-5 Samsara")
};

USTRUCT(BlueprintType)
struct FRankData
{
    GENERATED_BODY()
    UPROPERTY(EditAnywhere, BlueprintReadWrite) EMTFRank Rank;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FString  DisplayName;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    XPRequired;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    ClearanceGranted;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FString  UnlockedAbility;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FString  WeaponSlotBonus;
};

UCLASS()
class CONTAINMENTPROTOCOL_API URankSystem : public UGameInstanceSubsystem
{
    GENERATED_BODY()

public:
    virtual void Initialize(FSubsystemCollectionBase& Collection) override;

    UFUNCTION(BlueprintCallable)
    void CheckRankUp(class AMTFCharacter* Character, int32 CurrentXP, EMTFRank& OutRank);

    UFUNCTION(BlueprintCallable)
    FRankData GetRankData(EMTFRank Rank) const;

    UFUNCTION(BlueprintCallable)
    FString GetRankDisplayName(EMTFRank Rank) const;

    UFUNCTION(BlueprintCallable)
    int32 GetXPForRank(EMTFRank Rank) const;

    UFUNCTION(BlueprintCallable)
    bool IsEliteRank(EMTFRank Rank) const;

    // XP rewards
    UFUNCTION(BlueprintCallable) int32 GetXPForKill()             const { return 100; }
    UFUNCTION(BlueprintCallable) int32 GetXPForContainment()      const { return 500; }
    UFUNCTION(BlueprintCallable) int32 GetXPForObjective()        const { return 250; }
    UFUNCTION(BlueprintCallable) int32 GetXPForSquadAssist()      const { return 75;  }
    UFUNCTION(BlueprintCallable) int32 GetXPForSCPNeutralize()    const { return 1000;}

private:
    TArray<FRankData> RankTable;
    void BuildRankTable();
};
#include "Systems/RankSystem.h"
#include "Player/MTFCharacter.h"

void URankSystem::Initialize(FSubsystemCollectionBase& Collection)
{
    Super::Initialize(Collection);
    BuildRankTable();
}

void URankSystem::BuildRankTable()
{
    // Each entry: Rank, DisplayName, XPRequired, ClearanceGranted, UnlockedAbility, WeaponBonus
    RankTable = {
        { EMTFRank::SecurityRecruit,    "Security Recruit",     0,      1, "Baton + Taser",          "Melee only"             },
        { EMTFRank::SecurityGuard,      "Security Guard",       500,    1, "Patrol Pistol",          "+Pistol slot"           },
        { EMTFRank::SecurityCorporal,   "Security Corporal",    1500,   1, "Shotgun Issued",         "+Primary slot"          },
        { EMTFRank::SecurityLieutenant, "Security Lieutenant",  3000,   2, "Concussion Grenades",    "+Grenade slot"          },
        { EMTFRank::SecuritySergeant,   "Security Sergeant",    6000,   2, "Deployable Turret",      "+Equipment slot"        },
        { EMTFRank::SecurityMajor,      "Security Major",       10000,  3, "Exo-Armor Active",       "+Heavy armor"           },
        { EMTFRank::SecurityCaptain,    "Security Captain",     15000,  3, "Reinforcement Beacon",   "+Tactical slot"         },
        { EMTFRank::SecurityChief,      "Security Chief",       22000,  4, "Site Lockdown Remote",   "+Site override"         },
        { EMTFRank::Private,            "MTF Private",          0,      1, "Standard Loadout",       "Primary + Secondary"    },
        { EMTFRank::Corporal,           "MTF Corporal",         2000,   1, "Containment Dart Rifle", "+SMG slot"              },
        { EMTFRank::Sergeant,           "MTF Sergeant",         8000,   2, "Anomaly Scanner",        "+Tactical slot"         },
        { EMTFRank::Specialist,         "MTF Specialist",       18000,  3, "Class Ability Unlocked", "+Class gadget"          },
        { EMTFRank::Captain,            "MTF Captain",          35000,  4, "Foundation Airdrop",     "+Command abilities"     },
        { EMTFRank::Commander,          "MTF Commander",        55000,  4, "Squad Respawn Beacon",   "+UAV Command Drone"     },
        { EMTFRank::Nu7Operator,        "Nu-7 Hammer Down",     70000,  4, "Artillery Strike",       "+LMG + Javelin + APC"   },
        { EMTFRank::Alpha1Agent,        "Alpha-1 Red Right Hand",999999,5, "Ghost Cloak + O5 Key",   "+SCP-127 Anomalous Gun" },
        { EMTFRank::Tau5Soldier,        "Tau-5 Samsara",        0,      5, "Immortal Respawn",       "+Railgun + Dual Plasma" },
    };
}

void URankSystem::CheckRankUp(AMTFCharacter* Character, int32 CurrentXP, EMTFRank& OutRank)
{
    if (!Character) return;

    // Find the highest rank the player qualifies for
    EMTFRank HighestQualified = OutRank;
    for (const FRankData& RD : RankTable)
    {
        // Skip elite ranks — unlocked via special conditions
        if (IsEliteRank(RD.Rank)) continue;
        if (CurrentXP >= RD.XPRequired && RD.Rank > HighestQualified)
            HighestQualified = RD.Rank;
    }

    if (HighestQualified != OutRank)
    {
        OutRank = HighestQualified;
        FRankData NewData = GetRankData(HighestQualified);
        UE_LOG(LogTemp, Log, TEXT("RANK UP: %s — Clearance Level %d — Unlocked: %s"),
               *NewData.DisplayName, NewData.ClearanceGranted, *NewData.UnlockedAbility);
        // Broadcast rank-up event to UI / HUD
    }
}

FRankData URankSystem::GetRankData(EMTFRank Rank) const
{
    for (const FRankData& RD : RankTable)
        if (RD.Rank == Rank) return RD;
    return FRankData{};
}

FString URankSystem::GetRankDisplayName(EMTFRank Rank) const
{
    return GetRankData(Rank).DisplayName;
}

int32 URankSystem::GetXPForRank(EMTFRank Rank) const
{
    return GetRankData(Rank).XPRequired;
}

bool URankSystem::IsEliteRank(EMTFRank Rank) const
{
    return Rank == EMTFRank::Alpha1Agent ||
           Rank == EMTFRank::Tau5Soldier ||
           Rank == EMTFRank::Nu7Operator;
}
#pragma once
#include "CoreMinimal.h"
#include "Subsystems/WorldSubsystem.h"
#include "AlertSystem.generated.h"

UENUM(BlueprintType)
enum class EAlertLevel : uint8
{
    Green  UMETA(DisplayName="1 - Green  (Routine)"),
    Blue   UMETA(DisplayName="2 - Blue   (Anomaly Detected)"),
    Orange UMETA(DisplayName="3 - Orange (Containment Breach)"),
    Red    UMETA(DisplayName="4 - Red    (Multiple Breaches)"),
    Black  UMETA(DisplayName="5 - Black  (Apollyon Event)")
};

DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(FOnAlertLevelChanged, EAlertLevel, OldLevel, EAlertLevel, NewLevel);

UCLASS()
class CONTAINMENTPROTOCOL_API UAlertSystem : public UWorldSubsystem
{
    GENERATED_BODY()

public:
    UPROPERTY(BlueprintAssignable)
    FOnAlertLevelChanged OnAlertLevelChanged;

    UFUNCTION(BlueprintCallable) void RaiseAlert(int32 Steps = 1);
    UFUNCTION(BlueprintCallable) void LowerAlert(int32 Steps = 1);
    UFUNCTION(BlueprintCallable) void SetAlertLevel(EAlertLevel NewLevel);
    UFUNCTION(BlueprintCallable) void TriggerBlackSky();  // SCP-911 Awakened Form
    UFUNCTION(BlueprintPure)     EAlertLevel GetAlertLevel() const { return CurrentLevel; }
    UFUNCTION(BlueprintPure)     int32 GetAlertLevelInt()   const { return (int32)CurrentLevel + 1; }
    UFUNCTION(BlueprintPure)     FString GetAlertDescription() const;
    UFUNCTION(BlueprintCallable) void ReportSCPBreach(FName SCPID);
    UFUNCTION(BlueprintCallable) void ReportContainmentSuccess(FName SCPID);

    // Events that raise alert
    void OnPlayerCausedDisturbance();
    void OnSCPKilledCivilian();
    void OnSiteSecurityKilled();
    void OnMultipleSCPsBreach();

private:
    EAlertLevel CurrentLevel = EAlertLevel::Green;
    int32 ActiveBreachCount  = 0;
    TArray<FName> ActiveBreaches;
    void ApplyAlertEffects(EAlertLevel Level);
    void SpawnResponseForLevel(EAlertLevel Level);
};
#include "Systems/AlertSystem.h"
#include "Kismet/GameplayStatics.h"

void UAlertSystem::RaiseAlert(int32 Steps)
{
    int32 NewLevel = FMath::Clamp((int32)CurrentLevel + Steps, 0, 4);
    SetAlertLevel((EAlertLevel)NewLevel);
}
void UAlertSystem::LowerAlert(int32 Steps)
{
    int32 NewLevel = FMath::Clamp((int32)CurrentLevel - Steps, 0, 4);
    SetAlertLevel((EAlertLevel)NewLevel);
}
void UAlertSystem::SetAlertLevel(EAlertLevel NewLevel)
{
    if (NewLevel == CurrentLevel) return;
    EAlertLevel Old = CurrentLevel;
    CurrentLevel    = NewLevel;
    OnAlertLevelChanged.Broadcast(Old, NewLevel);
    ApplyAlertEffects(NewLevel);
    SpawnResponseForLevel(NewLevel);
    UE_LOG(LogTemp, Warning, TEXT("ALERT LEVEL CHANGED: %s"), *GetAlertDescription());
}
void UAlertSystem::TriggerBlackSky()
{
    SetAlertLevel(EAlertLevel::Black);
    // Trigger SCP-911 Awakened Form sequence
    // Blueprint handles sky change, storm effects, Gas Monster spawning
    UE_LOG(LogTemp, Error, TEXT("=== BLACK SKY EVENT INITIATED — SCP-911 AWAKENED FORM ==="));
}
void UAlertSystem::ReportSCPBreach(FName SCPID)
{
    if (!ActiveBreaches.Contains(SCPID))
    {
        ActiveBreaches.Add(SCPID);
        ActiveBreachCount++;
        if      (ActiveBreachCount == 1) RaiseAlert(1);
        else if (ActiveBreachCount == 2) RaiseAlert(1);
        else if (ActiveBreachCount >= 3) RaiseAlert(2);
    }
}
void UAlertSystem::ReportContainmentSuccess(FName SCPID)
{
    if (ActiveBreaches.Contains(SCPID))
    {
        ActiveBreaches.Remove(SCPID);
        ActiveBreachCount = FMath::Max(0, ActiveBreachCount - 1);
        if (ActiveBreachCount == 0) LowerAlert(1);
    }
}
FString UAlertSystem::GetAlertDescription() const
{
    switch (CurrentLevel)
    {
    case EAlertLevel::Green:  return "Level 1 — GREEN: Routine patrol. Standard security on post.";
    case EAlertLevel::Blue:   return "Level 2 — BLUE: Anomaly detected. MTF squad dispatched.";
    case EAlertLevel::Orange: return "Level 3 — ORANGE: Containment breach. Multi-squad + lockdown.";
    case EAlertLevel::Red:    return "Level 4 — RED: Multiple breaches. Nu-7 deployed. Evacuate.";
    case EAlertLevel::Black:  return "Level 5 — BLACK: APOLLYON EVENT. All forces engaged. O5 override.";
    }
    return "UNKNOWN";
}
void UAlertSystem::ApplyAlertEffects(EAlertLevel Level)
{
    // Blueprint / world-level effects triggered by level
    // Green  → normal ambient, guards on patrol
    // Blue   → alarm tones, MTF spawns
    // Orange → site lockdown blast doors close, red lighting
    // Red    → evacuation sirens, Nu-7 vehicles spawn
    // Black  → sky turns green-black, storm FX, SCP-911 sequence
}
void UAlertSystem::SpawnResponseForLevel(EAlertLevel Level)
{
    // Spawn appropriate AI responders
    switch (Level)
    {
    case EAlertLevel::Blue:   /* Spawn 4 MTF Private NPCs */     break;
    case EAlertLevel::Orange: /* Spawn MTF Captain squad x8 */   break;
    case EAlertLevel::Red:    /* Spawn Nu-7 APC + squad x12 */   break;
    case EAlertLevel::Black:  /* Spawn Omega-9 + Tau-5 */        break;
    default: break;
    }
}
void UAlertSystem::OnPlayerCausedDisturbance()  { RaiseAlert(1); }
void UAlertSystem::OnSCPKilledCivilian()        { RaiseAlert(1); }
void UAlertSystem::OnSiteSecurityKilled()       { if (ActiveBreachCount > 0) RaiseAlert(1); }
void UAlertSystem::OnMultipleSCPsBreach()       { RaiseAlert(2); }
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "WeaponBase.generated.h"

UENUM(BlueprintType)
enum class EWeaponType : uint8
{
    AssaultRifle, SMG, Shotgun, SniperRifle, LMG, Pistol,
    GrenadeLauncher, Launcher, Melee, Anomalous, ContainmentDevice
};

UENUM(BlueprintType)
enum class EFireMode : uint8 { Single, Burst, FullAuto };

USTRUCT(BlueprintType)
struct FWeaponStats
{
    GENERATED_BODY()
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    Damage          = 25.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    FireRate         = 600.f;  // RPM
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    Range            = 5000.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    ReloadTime       = 2.5f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    MagSize          = 30;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    CurrentAmmo      = 30;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    ReserveAmmo      = 120;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    HipfireSpread    = 3.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    ADSSpread        = 0.5f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    Recoil           = 1.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool     bSuppressed      = false;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool     bInfiniteAmmo    = false; // SCP-127
    UPROPERTY(EditAnywhere, BlueprintReadWrite) EFireMode FireMode        = EFireMode::FullAuto;
};

UCLASS(Abstract)
class CONTAINMENTPROTOCOL_API AWeaponBase : public AActor
{
    GENERATED_BODY()

public:
    AWeaponBase();
    virtual void BeginPlay() override;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Weapon")
    FString WeaponName = "Unknown Weapon";

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Weapon")
    EWeaponType WeaponType = EWeaponType::AssaultRifle;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Weapon")
    FWeaponStats Stats;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category="Weapon")
    USkeletalMeshComponent* WeaponMesh;

    // ── Core actions ──────────────────────────────────────────────────
    UFUNCTION(BlueprintCallable) virtual void StartFire();
    UFUNCTION(BlueprintCallable) virtual void StopFire();
    UFUNCTION(BlueprintCallable) virtual void Reload();
    UFUNCTION(BlueprintCallable) virtual void Fire();

    // ── State ─────────────────────────────────────────────────────────
    UFUNCTION(BlueprintPure) bool CanFire()    const;
    UFUNCTION(BlueprintPure) bool IsReloading()const { return bIsReloading; }
    UFUNCTION(BlueprintPure) int32 GetAmmo()   const { return Stats.CurrentAmmo; }

protected:
    bool bIsFiring     = false;
    bool bIsReloading  = false;
    FTimerHandle FireTimer;
    FTimerHandle ReloadTimer;

    virtual void PerformLineTrace();
    virtual void ApplyDamageToTarget(AActor* Target, float Dmg);
    void PlayFireEffects(); // Sound + muzzle flash
    void HandleRecoil();
    float GetCurrentSpread() const;
};

// ──────────────────────────────────────────────────────────────────────────────
// Concrete weapon classes
// ──────────────────────────────────────────────────────────────────────────────

UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M4A1       : public AWeaponBase { GENERATED_BODY() public: AWeapon_M4A1(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_HK416      : public AWeaponBase { GENERATED_BODY() public: AWeapon_HK416(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SCARH      : public AWeaponBase { GENERATED_BODY() public: AWeapon_SCARH(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_MP5K       : public AWeaponBase { GENERATED_BODY() public: AWeapon_MP5K(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_P90        : public AWeaponBase { GENERATED_BODY() public: AWeapon_P90(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Vector     : public AWeaponBase { GENERATED_BODY() public: AWeapon_Vector(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M249       : public AWeaponBase { GENERATED_BODY() public: AWeapon_M249(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M60E4      : public AWeaponBase { GENERATED_BODY() public: AWeapon_M60E4(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Remington870: public AWeaponBase { GENERATED_BODY() public: AWeapon_Remington870(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SPAS12     : public AWeaponBase { GENERATED_BODY() public: AWeapon_SPAS12(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_AA12       : public AWeaponBase { GENERATED_BODY() public: AWeapon_AA12(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SR25       : public AWeaponBase { GENERATED_BODY() public: AWeapon_SR25(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Glock17    : public AWeaponBase { GENERATED_BODY() public: AWeapon_Glock17(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_DesertEagle: public AWeaponBase { GENERATED_BODY() public: AWeapon_DesertEagle(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Mk23SOCOM  : public AWeaponBase { GENERATED_BODY() public: AWeapon_Mk23SOCOM(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M32GL      : public AWeaponBase { GENERATED_BODY() public: AWeapon_M32GL(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Javelin    : public AWeaponBase { GENERATED_BODY() public: AWeapon_Javelin(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Railgun    : public AWeaponBase { GENERATED_BODY() public: AWeapon_Railgun(); };  // Tau-5
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SCP127     : public AWeaponBase { GENERATED_BODY() public: AWeapon_SCP127(); };  // Alpha-1
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_ContainmentDart : public AWeaponBase { GENERATED_BODY() public: AWeapon_ContainmentDart(); };
#include "Weapons/WeaponBase.h"
#include "Player/MTFCharacter.h"
#include "Kismet/GameplayStatics.h"
#include "DrawDebugHelpers.h"

AWeaponBase::AWeaponBase()
{
    WeaponMesh = CreateDefaultSubobject<USkeletalMeshComponent>(TEXT("WeaponMesh"));
    RootComponent = WeaponMesh;
    bReplicates = true;
}
void AWeaponBase::BeginPlay() { Super::BeginPlay(); }

void AWeaponBase::StartFire()
{
    if (!CanFire()) return;
    bIsFiring = true;
    float FireInterval = 60.f / Stats.FireRate;
    if (Stats.FireMode == EFireMode::FullAuto)
        GetWorldTimerManager().SetTimer(FireTimer, this, &AWeaponBase::Fire, FireInterval, true, 0.f);
    else
        Fire();
}
void AWeaponBase::StopFire()
{
    bIsFiring = false;
    GetWorldTimerManager().ClearTimer(FireTimer);
}
void AWeaponBase::Fire()
{
    if (!CanFire()) { StopFire(); return; }
    if (!Stats.bInfiniteAmmo) Stats.CurrentAmmo--;
    PerformLineTrace();
    PlayFireEffects();
    HandleRecoil();
    if (Stats.CurrentAmmo <= 0) Reload();
}
void AWeaponBase::Reload()
{
    if (bIsReloading) return;
    if (Stats.bInfiniteAmmo) return;
    if (Stats.ReserveAmmo <= 0) return;
    StopFire();
    bIsReloading = true;
    GetWorldTimerManager().SetTimer(ReloadTimer, [this](){
        int32 Needed   = Stats.MagSize - Stats.CurrentAmmo;
        int32 Transfer = FMath::Min(Needed, Stats.ReserveAmmo);
        Stats.CurrentAmmo  += Transfer;
        Stats.ReserveAmmo  -= Transfer;
        bIsReloading = false;
    }, Stats.ReloadTime, false);
}
bool AWeaponBase::CanFire() const
{
    return !bIsReloading && (Stats.CurrentAmmo > 0 || Stats.bInfiniteAmmo);
}
void AWeaponBase::PerformLineTrace()
{
    if (!GetOwner()) return;
    AMTFCharacter* Owner = Cast<AMTFCharacter>(GetOwner());
    if (!Owner) return;

    UCameraComponent* Cam = Owner->FindComponentByClass<UCameraComponent>();
    if (!Cam) return;

    FVector Start     = Cam->GetComponentLocation();
    float   Spread    = GetCurrentSpread();
    FVector Direction = Cam->GetForwardVector()
        + FVector(FMath::RandRange(-Spread, Spread),
                  FMath::RandRange(-Spread, Spread),
                  FMath::RandRange(-Spread, Spread)) * 0.01f;
    Direction.Normalize();
    FVector End = Start + Direction * Stats.Range;

    FHitResult Hit;
    FCollisionQueryParams Params;
    Params.AddIgnoredActor(Owner);
    Params.AddIgnoredActor(this);

    if (GetWorld()->LineTraceSingleByChannel(Hit, Start, End, ECC_Visibility, Params))
    {
        ApplyDamageToTarget(Hit.GetActor(), Stats.Damage);
        DrawDebugLine(GetWorld(), Start, Hit.ImpactPoint, FColor::Red, false, 0.05f);
    }
}
void AWeaponBase::ApplyDamageToTarget(AActor* Target, float Dmg)
{
    if (!Target) return;
    UGameplayStatics::ApplyDamage(Target, Dmg, GetOwner()->GetInstigatorController(), this,
                                  UDamageType::StaticClass());
}
void AWeaponBase::PlayFireEffects()
{
    // Blueprint/animation notifies handle muzzle flash, sound, shell eject
}
void AWeaponBase::HandleRecoil()
{
    if (!GetOwner()) return;
    AController* PC = Cast<APawn>(GetOwner())->GetController();
    if (!PC) return;
    PC->SetControlRotation(PC->GetControlRotation() +
        FRotator(-Stats.Recoil * FMath::RandRange(0.5f, 1.5f), 0.f, 0.f));
}
float AWeaponBase::GetCurrentSpread() const
{
    AMTFCharacter* Owner = Cast<AMTFCharacter>(GetOwner());
    return Owner && Owner->GetVelocity().IsNearlyZero() ? Stats.ADSSpread : Stats.HipfireSpread;
}

// ── Concrete weapon constructors ─────────────────────────────────────────────
AWeapon_M4A1::AWeapon_M4A1()        { WeaponName="M4A1 Carbine";   Stats={25,800,5000,2.4f,30,30,120,3.f,0.5f,1.0f,false,false,EFireMode::FullAuto}; }
AWeapon_HK416::AWeapon_HK416()      { WeaponName="HK416";          Stats={28,700,5500,2.5f,30,30,120,3.f,0.4f,0.9f,false,false,EFireMode::FullAuto}; }
AWeapon_SCARH::AWeapon_SCARH()      { WeaponName="SCAR-H";         Stats={45,500,7000,2.8f,20,20,80, 4.f,0.6f,1.5f,false,false,EFireMode::Single};   }
AWeapon_MP5K::AWeapon_MP5K()        { WeaponName="MP5K";           Stats={18,900,2000,2.0f,30,30,150,4.f,1.0f,0.7f,false,false,EFireMode::FullAuto}; }
AWeapon_P90::AWeapon_P90()          { WeaponName="P90 (Suppressed)";Stats={15,900,2500,2.2f,50,50,150,3.5f,0.8f,0.5f,true,false,EFireMode::FullAuto};}
AWeapon_Vector::AWeapon_Vector()    { WeaponName="Vector SMG";     Stats={20,1200,2000,1.8f,25,25,125,4.f,0.9f,0.6f,false,false,EFireMode::FullAuto};}
AWeapon_M249::AWeapon_M249()        { WeaponName="M249 SAW";       Stats={30,700,6000,5.0f,100,100,200,6.f,1.5f,1.2f,false,false,EFireMode::FullAuto};}
AWeapon_M60E4::AWeapon_M60E4()      { WeaponName="M60E4 LMG";      Stats={35,600,6000,6.0f,200,200,400,7.f,2.f,1.4f,false,false,EFireMode::FullAuto};}
AWeapon_Remington870::AWeapon_Remington870(){ WeaponName="Remington 870"; Stats={80,60,1000,2.0f,6,6,30,10.f,6.f,2.f,false,false,EFireMode::Single}; }
AWeapon_SPAS12::AWeapon_SPAS12()    { WeaponName="SPAS-12";        Stats={85,100,1200,2.2f,8,8,32,10.f,6.f,2.f,false,false,EFireMode::Single};       }
AWeapon_AA12::AWeapon_AA12()        { WeaponName="AA-12 Auto";     Stats={70,300,1000,3.0f,20,20,60,12.f,8.f,2.5f,false,false,EFireMode::FullAuto};  }
AWeapon_SR25::AWeapon_SR25()        { WeaponName="SR-25 Sniper";   Stats={120,60,15000,3.5f,10,10,40,0.1f,0.05f,3.f,false,false,EFireMode::Single};  }
AWeapon_Glock17::AWeapon_Glock17()  { WeaponName="Glock 17";       Stats={22,400,2000,1.5f,17,17,51,5.f,1.5f,0.8f,false,false,EFireMode::Single};   }
AWeapon_DesertEagle::AWeapon_DesertEagle(){ WeaponName="Desert Eagle .50";Stats={65,200,2000,1.8f,7,7,21,4.f,1.f,2.f,false,false,EFireMode::Single};}
AWeapon_Mk23SOCOM::AWeapon_Mk23SOCOM(){ WeaponName="Mk23 SOCOM";   Stats={28,300,2500,1.6f,12,12,48,2.f,0.5f,0.5f,true,false,EFireMode::Single};    }
AWeapon_M32GL::AWeapon_M32GL()      { WeaponName="M32 Grenade Launcher";Stats={200,60,3000,4.f,6,6,12,15.f,10.f,0.f,false,false,EFireMode::Single};  }
AWeapon_Javelin::AWeapon_Javelin()  { WeaponName="FGM-148 Javelin";Stats={2000,10,50000,6.f,1,1,3,0.f,0.f,0.f,false,false,EFireMode::Single};        }
AWeapon_Railgun::AWeapon_Railgun()  { WeaponName="Tau-5 Railgun";  Stats={5000,20,100000,3.f,5,5,20,0.f,0.f,0.f,false,false,EFireMode::Single};      }
AWeapon_SCP127::AWeapon_SCP127()    { WeaponName="SCP-127 (The Gun)";Stats={35,600,4000,0.f,999,999,0,2.f,0.5f,0.8f,true,true,EFireMode::FullAuto};  }
AWeapon_ContainmentDart::AWeapon_ContainmentDart(){ WeaponName="Containment Dart Rifle";Stats={1,60,3000,3.f,8,8,24,1.f,0.2f,0.f,true,false,EFireMode::Single}; }
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "SCPBase.generated.h"

UENUM(BlueprintType)
enum class ESCPClass : uint8 { Safe, Euclid, Keter, Apollyon };

UENUM(BlueprintType)
enum class ESCPState : uint8
{
    Idle, Patrolling, Alerted, Chasing, Attacking, Contained, Dead, SpecialState
};

UCLASS(Abstract)
class CONTAINMENTPROTOCOL_API ASCPBase : public ACharacter
{
    GENERATED_BODY()

public:
    ASCPBase();

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="SCP") FName    SCPID;
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="SCP") FString  SCPName;
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="SCP") ESCPClass ObjectClass  = ESCPClass::Euclid;
    UPROPERTY(Replicated,  BlueprintReadWrite, Category="SCP") float     Health        = 1000.f;
    UPROPERTY(EditAnywhere,BlueprintReadWrite, Category="SCP") float     MaxHealth     = 1000.f;
    UPROPERTY(Replicated,  BlueprintReadWrite, Category="SCP") ESCPState CurrentState  = ESCPState::Idle;
    UPROPERTY(EditAnywhere,BlueprintReadWrite, Category="SCP") float     DetectionRange= 1500.f;
    UPROPERTY(EditAnywhere,BlueprintReadWrite, Category="SCP") float     AttackRange   = 150.f;
    UPROPERTY(EditAnywhere,BlueprintReadWrite, Category="SCP") float     AttackDamage  = 50.f;
    UPROPERTY(EditAnywhere,BlueprintReadWrite, Category="SCP") bool      bCanBeKilled  = true;
    UPROPERTY(EditAnywhere,BlueprintReadWrite, Category="SCP") bool      bRegenHealth  = false;
    UPROPERTY(EditAnywhere,BlueprintReadWrite, Category="SCP") float     RegenRate     = 0.f;

    UFUNCTION(BlueprintCallable) virtual void OnContained();
    UFUNCTION(BlueprintCallable) virtual void OnBreach();
    UFUNCTION(BlueprintCallable) virtual void PerformSpecialAbility();
    UFUNCTION(BlueprintCallable) virtual bool CanBeContainedBy(class AMTFCharacter* Agent);

    virtual float TakeDamage(float Damage, FDamageEvent const& DmgEvent,
                             AController* Instigator, AActor* DamageCauser) override;

protected:
    virtual void BeginPlay() override;
    virtual void Tick(float DeltaTime) override;
    UFUNCTION(BlueprintCallable) virtual void UpdateAI(float DeltaTime);
    UFUNCTION(BlueprintCallable) virtual void Die();
    UFUNCTION(BlueprintCallable) AMTFCharacter* FindNearestPlayer() const;
    UFUNCTION(BlueprintCallable) TArray<AMTFCharacter*> FindAllPlayersInRange(float Range) const;

    UPROPERTY() class AAIController* AIController;
    bool bIsContained = false;
};
#pragma once
#include "SCPs/SCPBase.h"
#include "SCP_173.generated.h"

// SCP-173 "The Sculpture"
// Rules: Cannot move while ANY player is looking at it.
//        Teleports behind players when unobserved. Instant neck snap on contact.

UCLASS()
class CONTAINMENTPROTOCOL_API ASCP_173 : public ASCPBase
{
    GENERATED_BODY()
public:
    ASCP_173();

protected:
    virtual void BeginPlay() override;
    virtual void Tick(float DeltaTime) override;
    virtual void UpdateAI(float DeltaTime) override;
    virtual void PerformSpecialAbility() override; // Neck snap

private:
    // Returns true if ANY player is looking at this actor
    bool IsObservedByAnyPlayer() const;
    bool IsInLineOfSight(class AMTFCharacter* Player) const;

    // Teleport directly behind nearest blinking player
    void TeleportBehindTarget(AMTFCharacter* Target);
    void NeckSnap(AMTFCharacter* Target);

    float TeleportSpeed = 999.f;    // "instant" when unobserved
    float TimeUnobserved = 0.f;
    float TeleportCooldown = 0.f;
    bool  bFrozen = false;          // true = at least one player watching
};#include "SCPs/SCP_173.h"
#include "Player/MTFCharacter.h"
#include "Kismet/GameplayStatics.h"
#include "GameFramework/CharacterMovementComponent.h"

ASCP_173::ASCP_173()
{
    SCPID        = "SCP-173";
    SCPName      = "The Sculpture";
    ObjectClass  = ESCPClass::Euclid;
    MaxHealth    = 99999.f;   // effectively indestructible — contained not killed
    Health       = MaxHealth;
    bCanBeKilled = false;
    AttackDamage = 99999.f;   // neck snap = instant death
    AttackRange  = 120.f;
    GetCharacterMovement()->MaxWalkSpeed = 600.f;
}

void ASCP_173::BeginPlay()
{
    Super::BeginPlay();
}

void ASCP_173::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    UpdateAI(DeltaTime);
    if (TeleportCooldown > 0.f) TeleportCooldown -= DeltaTime;
}

void ASCP_173::UpdateAI(float DeltaTime)
{
    bFrozen = IsObservedByAnyPlayer();

    if (bFrozen)
    {
        // Completely stop movement
        GetCharacterMovement()->StopMovementImmediately();
        TimeUnobserved = 0.f;
        return;
    }

    // Unobserved: hunt nearest player
    TimeUnobserved += DeltaTime;
    AMTFCharacter* Target = FindNearestPlayer();
    if (!Target) return;

    float DistToTarget = FVector::Dist(GetActorLocation(), Target->GetActorLocation());

    // If within attack range: kill
    if (DistToTarget <= AttackRange)
    {
        NeckSnap(Target);
        return;
    }

    // If player is blinking: teleport right behind them
    if (Target->GetBlinkMeter() <= 5.f && TeleportCooldown <= 0.f)
    {
        TeleportBehindTarget(Target);
        return;
    }

    // Move toward target at extreme speed
    FVector Dir = (Target->GetActorLocation() - GetActorLocation()).GetSafeNormal();
    AddMovementInput(Dir, 1.0f);
    GetCharacterMovement()->MaxWalkSpeed = 600.f;
}

bool ASCP_173::IsObservedByAnyPlayer() const
{
    TArray<AActor*> Players;
    UGameplayStatics::GetAllActorsOfClass(GetWorld(), AMTFCharacter::StaticClass(), Players);
    for (AActor* P : Players)
    {
        if (IsInLineOfSight(Cast<AMTFCharacter>(P))) return true;
    }
    return false;
}

bool ASCP_173::IsInLineOfSight(AMTFCharacter* Player) const
{
    if (!Player) return false;
    UCameraComponent* Cam = Player->FindComponentByClass<UCameraComponent>();
    if (!Cam) return false;

    FVector CamLoc   = Cam->GetComponentLocation();
    FVector CamFwd   = Cam->GetForwardVector();
    FVector ToSCP    = (GetActorLocation() - CamLoc).GetSafeNormal();
    float   DotProd  = FVector::DotProduct(CamFwd, ToSCP);

    if (DotProd < 0.3f) return false; // outside FOV ~72 degrees

    // Line trace check — no wall in between
    FHitResult Hit;
    FCollisionQueryParams Params;
    Params.AddIgnoredActor(Player);
    if (GetWorld()->LineTraceSingleByChannel(Hit, CamLoc, GetActorLocation(), ECC_Visibility, Params))
        return Hit.GetActor() == this;

    return false;
}

void ASCP_173::TeleportBehindTarget(AMTFCharacter* Target)
{
    if (!Target) return;
    FVector Behind = Target->GetActorLocation() - Target->GetActorForwardVector() * 100.f;
    Behind.Z = Target->GetActorLocation().Z;
    SetActorLocation(Behind, false, nullptr, ETeleportType::TeleportPhysics);
    TeleportCooldown = 2.f;
}

void ASCP_173::NeckSnap(AMTFCharacter* Target)
{
    if (!Target) return;
    // Instant kill — bypasses armor
    UGameplayStatics::ApplyDamage(Target, 99999.f, nullptr, this, UDamageType::StaticClass());
}

void ASCP_173::PerformSpecialAbility()
{
    AMTFCharacter* Target = FindNearestPlayer();
    if (Target && !bFrozen) NeckSnap(Target);
}#pragma once
#include "SCPs/SCPBase.h"
#include "SCP_096.generated.h"

UENUM(BlueprintType)
enum class E096State : uint8 { Docile, Crying, Enraged, Returning };

UCLASS()
class CONTAINMENTPROTOCOL_API ASCP_096 : public ASCPBase
{
    GENERATED_BODY()
public:
    ASCP_096();

protected:
    virtual void Tick(float DeltaTime) override;
    virtual void UpdateAI(float DeltaTime) override;
    virtual void PerformSpecialAbility() override;

public:
    // Called when any player looks at SCP-096's face
    UFUNCTION(BlueprintCallable) void OnFaceViewed(class AMTFCharacter* Viewer);
    UFUNCTION(BlueprintPure)     bool IsEnraged() const { return State096 == E096State::Enraged; }
    UFUNCTION(BlueprintPure)     E096State GetState096() const { return State096; }

private:
    E096State State096 = E096State::Docile;
    TArray<AMTFCharacter*> TargetQueue;  // all players who looked at the face
    AMTFCharacter* CurrentTarget = nullptr;
    float CryingTimer     = 0.f;
    float CryingDuration  = 5.f;   // seconds of crying before rage sprint
    float RageSpeed       = 9000.f;// Mach 1 approximation in cm/s

    void EnterCrying(AMTFCharacter* Trigger);
    void EnterRage();
    void KillTarget(AMTFCharacter* Target);
    void ReturnToDocile();

    // Returns true if THIS player has SCP-096's face in their FOV
    bool PlayerViewingFace(AMTFCharacter* Player) const;
};#include "SCPs/SCP_096.h"
#include "Player/MTFCharacter.h"
#include "Kismet/GameplayStatics.h"
#include "GameFramework/CharacterMovementComponent.h"

ASCP_096::ASCP_096()
{
    SCPID        = "SCP-096";
    SCPName      = "The Shy Guy";
    ObjectClass  = ESCPClass::Keter;
    MaxHealth    = 500.f;
    Health       = MaxHealth;
    bCanBeKilled = false;
    AttackDamage = 99999.f;
    GetCharacterMovement()->MaxWalkSpeed = 100.f; // slow when docile
}

void ASCP_096::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    UpdateAI(DeltaTime);

    // Continuously scan all players — if any look at the face, trigger
    if (State096 == E096State::Docile || State096 == E096State::Crying)
    {
        TArray<AActor*> Players;
        UGameplayStatics::GetAllActorsOfClass(GetWorld(), AMTFCharacter::StaticClass(), Players);
        for (AActor* P : Players)
        {
            AMTFCharacter* Player = Cast<AMTFCharacter>(P);
            if (Player && PlayerViewingFace(Player))
                OnFaceViewed(Player);
        }
    }
}

void ASCP_096::UpdateAI(float DeltaTime)
{
    switch (State096)
    {
    case E096State::Docile:
        GetCharacterMovement()->StopMovementImmediately();
        break;

    case E096State::Crying:
        CryingTimer += DeltaTime;
        GetCharacterMovement()->StopMovementImmediately();
        if (CryingTimer >= CryingDuration) EnterRage();
        break;

    case E096State::Enraged:
        if (!CurrentTarget) { ReturnToDocile(); return; }
        {
            float Dist = FVector::Dist(GetActorLocation(), CurrentTarget->GetActorLocation());
            if (Dist <= AttackRange)
            {
                KillTarget(CurrentTarget);
                TargetQueue.Remove(CurrentTarget);
                CurrentTarget = TargetQueue.Num() > 0 ? TargetQueue[0] : nullptr;
                if (!CurrentTarget) ReturnToDocile();
            }
            else
            {
                FVector Dir = (CurrentTarget->GetActorLocation() - GetActorLocation()).GetSafeNormal();
                AddMovementInput(Dir, 1.f);
                // Destroy walls in path (Chaos Destruction in UE5)
            }
        }
        break;

    case E096State::Returning:
        // Walk back to original idle position, crouch, return to docile
        ReturnToDocile();
        break;
    }
}

void ASCP_096::OnFaceViewed(AMTFCharacter* Viewer)
{
    if (!Viewer) return;
    if (!TargetQueue.Contains(Viewer))
    {
        TargetQueue.Add(Viewer);
        // Warn player with red screen flash (Blueprint)
    }
    if (State096 == E096State::Docile) EnterCrying(Viewer);
}

void ASCP_096::EnterCrying(AMTFCharacter* Trigger)
{
    State096     = E096State::Crying;
    CryingTimer  = 0.f;
    // Play crying audio, hands on face animation
}

void ASCP_096::EnterRage()
{
    State096 = E096State::Enraged;
    if (TargetQueue.Num() > 0) CurrentTarget = TargetQueue[0];
    GetCharacterMovement()->MaxWalkSpeed = RageSpeed;
    // Play SCREAMING audio, screen shake for all players in range
}

void ASCP_096::KillTarget(AMTFCharacter* Target)
{
    if (!Target) return;
    UGameplayStatics::ApplyDamage(Target, 99999.f, nullptr, this, UDamageType::StaticClass());
}

void ASCP_096::ReturnToDocile()
{
    State096 = E096State::Docile;
    TargetQueue.Empty();
    CurrentTarget = nullptr;
    GetCharacterMovement()->MaxWalkSpeed = 100.f;
    CryingTimer = 0.f;
}

bool ASCP_096::PlayerViewingFace(AMTFCharacter* Player) const
{
    if (!Player) return false;
    UCameraComponent* Cam = Player->FindComponentByClass<UCameraComponent>();
    if (!Cam) return false;

    FVector ToSCP096   = (GetActorLocation() - Cam->GetComponentLocation()).GetSafeNormal();
    float   Dot        = FVector::DotProduct(Cam->GetForwardVector(), ToSCP096);
    if (Dot < 0.5f) return false; // not looking in SCP-096 direction

    // Check if facing toward SCP-096 face specifically (front of mesh)
    FVector FaceDir    = GetActorForwardVector();
    float   FaceDot    = FVector::DotProduct(FaceDir, ToSCP096 * -1.f);
    return FaceDot > 0.3f; // face is visible to player
}

void ASCP_096::PerformSpecialAbility()
{
    if (TargetQueue.Num() > 0 && State096 == E096State::Docile)
        EnterCrying(TargetQueue[0]);
}#include "SCPs/SCP_096.h"
#include "Player/MTFCharacter.h"
#include "Kismet/GameplayStatics.h"
#include "GameFramework/CharacterMovementComponent.h"

ASCP_096::ASCP_096()
{
    SCPID        = "SCP-096";
    SCPName      = "The Shy Guy";
    ObjectClass  = ESCPClass::Keter;
    MaxHealth    = 500.f;
    Health       = MaxHealth;
    bCanBeKilled = false;
    AttackDamage = 99999.f;
    GetCharacterMovement()->MaxWalkSpeed = 100.f; // slow when docile
}

void ASCP_096::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    UpdateAI(DeltaTime);

    // Continuously scan all players — if any look at the face, trigger
    if (State096 == E096State::Docile || State096 == E096State::Crying)
    {
        TArray<AActor*> Players;
        UGameplayStatics::GetAllActorsOfClass(GetWorld(), AMTFCharacter::StaticClass(), Players);
        for (AActor* P : Players)
        {
            AMTFCharacter* Player = Cast<AMTFCharacter>(P);
            if (Player && PlayerViewingFace(Player))
                OnFaceViewed(Player);
        }
    }
}

void ASCP_096::UpdateAI(float DeltaTime)
{
    switch (State096)
    {
    case E096State::Docile:
        GetCharacterMovement()->StopMovementImmediately();
        break;

    case E096State::Crying:
        CryingTimer += DeltaTime;
        GetCharacterMovement()->StopMovementImmediately();
        if (CryingTimer >= CryingDuration) EnterRage();
        break;

    case E096State::Enraged:
        if (!CurrentTarget) { ReturnToDocile(); return; }
        {
            float Dist = FVector::Dist(GetActorLocation(), CurrentTarget->GetActorLocation());
            if (Dist <= AttackRange)
            {
                KillTarget(CurrentTarget);
                TargetQueue.Remove(CurrentTarget);
                CurrentTarget = TargetQueue.Num() > 0 ? TargetQueue[0] : nullptr;
                if (!CurrentTarget) ReturnToDocile();
            }
            else
            {
                FVector Dir = (CurrentTarget->GetActorLocation() - GetActorLocation()).GetSafeNormal();
                AddMovementInput(Dir, 1.f);
                // Destroy walls in path (Chaos Destruction in UE5)
            }
        }
        break;

    case E096State::Returning:
        // Walk back to original idle position, crouch, return to docile
        ReturnToDocile();
        break;
    }
}

void ASCP_096::OnFaceViewed(AMTFCharacter* Viewer)
{
    if (!Viewer) return;
    if (!TargetQueue.Contains(Viewer))
    {
        TargetQueue.Add(Viewer);
        // Warn player with red screen flash (Blueprint)
    }
    if (State096 == E096State::Docile) EnterCrying(Viewer);
}

void ASCP_096::EnterCrying(AMTFCharacter* Trigger)
{
    State096     = E096State::Crying;
    CryingTimer  = 0.f;
    // Play crying audio, hands on face animation
}

void ASCP_096::EnterRage()
{
    State096 = E096State::Enraged;
    if (TargetQueue.Num() > 0) CurrentTarget = TargetQueue[0];
    GetCharacterMovement()->MaxWalkSpeed = RageSpeed;
    // Play SCREAMING audio, screen shake for all players in range
}

void ASCP_096::KillTarget(AMTFCharacter* Target)
{
    if (!Target) return;
    UGameplayStatics::ApplyDamage(Target, 99999.f, nullptr, this, UDamageType::StaticClass());
}

void ASCP_096::ReturnToDocile()
{
    State096 = E096State::Docile;
    TargetQueue.Empty();
    CurrentTarget = nullptr;
    GetCharacterMovement()->MaxWalkSpeed = 100.f;
    CryingTimer = 0.f;
}

bool ASCP_096::PlayerViewingFace(AMTFCharacter* Player) const
{
    if (!Player) return false;
    UCameraComponent* Cam = Player->FindComponentByClass<UCameraComponent>();
    if (!Cam) return false;

    FVector ToSCP096   = (GetActorLocation() - Cam->GetComponentLocation()).GetSafeNormal();
    float   Dot        = FVector::DotProduct(Cam->GetForwardVector(), ToSCP096);
    if (Dot < 0.5f) return false; // not looking in SCP-096 direction

    // Check if facing toward SCP-096 face specifically (front of mesh)
    FVector FaceDir    = GetActorForwardVector();
    float   FaceDot    = FVector::DotProduct(FaceDir, ToSCP096 * -1.f);
    return FaceDot > 0.3f; // face is visible to player
}

void ASCP_096::PerformSpecialAbility()
{
    if (TargetQueue.Num() > 0 && State096 == E096State::Docile)
        EnterCrying(TargetQueue[0]);
}#pragma once
#include "SCPs/SCPBase.h"
#include "SCP_049.generated.h"

UCLASS()
class CONTAINMENTPROTOCOL_API ASCP_049 : public ASCPBase
{
    GENERATED_BODY()
public:
    ASCP_049();

protected:
    virtual void Tick(float DeltaTime) override;
    virtual void UpdateAI(float DeltaTime) override;
    virtual void PerformSpecialAbility() override;

private:
    void TouchKill(AMTFCharacter* Target);
    void ReanimateCorpse(FVector Location);
    float TouchCooldown = 0.f;

    // Spawned zombie subclass
    UPROPERTY(EditDefaultsOnly)
    TSubclassOf<class ASCP_049_2> ZombieClass;
};

// SCP-049-2: reanimated zombie soldiers
UCLASS()
class CONTAINMENTPROTOCOL_API ASCP_049_2 : public ASCPBase
{
    GENERATED_BODY()
public:
    ASCP_049_2();
protected:
    virtual void UpdateAI(float DeltaTime) override;
private:
    void GrabPlayer(AMTFCharacter* Target);
    float GrabCooldown = 0.f;
};#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "Systems/RankSystem.h"
#include "Systems/AlertSystem.h"
#include "MTFCharacter.generated.h"

UENUM(BlueprintType)
enum class EOperatorClass : uint8
{
    Demo      UMETA(DisplayName="Demo Specialist"),
    Medic     UMETA(DisplayName="Medic Specialist"),
    Scout     UMETA(DisplayName="Scout Specialist"),
    Tech      UMETA(DisplayName="Tech Specialist"),
    Heavy     UMETA(DisplayName="Heavy Operator"),
    Stealth   UMETA(DisplayName="Stealth / Alpha-1"),
    Cyborg    UMETA(DisplayName="Tau-5 Samsara"),
    Military  UMETA(DisplayName="Nu-7 Hammer Down")
};

USTRUCT(BlueprintType)
struct FVitalStats
{
    GENERATED_BODY()
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float Health        = 100.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float MaxHealth     = 100.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float Armor         = 0.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float MaxArmor      = 100.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float Stamina       = 100.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float MaxStamina    = 100.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float OxygenLevel   = 100.f; // vs SCP-911 toxic atm
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool  bIsInfected   = false; // SCP-049 / SCP-008
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float InfectionTimer= 0.f;
};

UCLASS()
class CONTAINMENTPROTOCOL_API AMTFCharacter : public ACharacter
{
    GENERATED_BODY()

public:
    AMTFCharacter();

protected:
    virtual void BeginPlay() override;
    virtual void Tick(float DeltaTime) override;
    virtual void SetupPlayerInputComponent(class UInputComponent* Input) override;

    // ── Vitals ──────────────────────────────────────────────────────────
    UPROPERTY(Replicated, BlueprintReadWrite, Category="Vitals")
    FVitalStats Vitals;

    // ── Rank & Class ────────────────────────────────────────────────────
    UPROPERTY(Replicated, BlueprintReadWrite, Category="Rank")
    EMTFRank CurrentRank = EMTFRank::Private;

    UPROPERTY(Replicated, BlueprintReadWrite, Category="Rank")
    EOperatorClass OperatorClass = EOperatorClass::Heavy;

    UPROPERTY(Replicated, BlueprintReadWrite, Category="Rank")
    int32 XP = 0;

    UPROPERTY(Replicated, BlueprintReadWrite, Category="Rank")
    int32 ClearanceLevel = 1;

    // ── Weapons ─────────────────────────────────────────────────────────
    UPROPERTY(Replicated, BlueprintReadWrite, Category="Weapons")
    class AWeaponBase* PrimaryWeapon;

    UPROPERTY(Replicated, BlueprintReadWrite, Category="Weapons")
    class AWeaponBase* SecondaryWeapon;

    UPROPERTY(Replicated, BlueprintReadWrite, Category="Weapons")
    class AWeaponBase* ActiveWeapon;

    // ── Abilities ───────────────────────────────────────────────────────
    UPROPERTY(BlueprintReadWrite, Category="Abilities")
    bool bGhostCloakActive   = false;

    UPROPERTY(BlueprintReadWrite, Category="Abilities")
    float GhostCloakDuration = 8.f;

    UPROPERTY(BlueprintReadWrite, Category="Abilities")
    float GhostCloakCooldown = 0.f;

    UPROPERTY(BlueprintReadWrite, Category="Abilities")
    bool bHazmatActive       = false;   // protection vs SCP-911 toxic atmosphere

    UPROPERTY(BlueprintReadWrite, Category="Abilities")
    bool bIsTau5             = false;   // enables respawn mechanic
    
    UPROPERTY(BlueprintReadWrite, Category="Abilities")
    int32 Tau5RespawnCooldown= 30;

    // ── Movement ────────────────────────────────────────────────────────
    UPROPERTY(BlueprintReadWrite, Category="Movement")
    bool bIsSprinting        = false;

    UPROPERTY(BlueprintReadWrite, Category="Movement")
    bool bIsCrouching        = false;

    UPROPERTY(BlueprintReadWrite, Category="Movement")
    bool bIsADS              = false; // Aim Down Sights

    UPROPERTY(EditDefaultsOnly, Category="Movement")
    float WalkSpeed          = 400.f;

    UPROPERTY(EditDefaultsOnly, Category="Movement")
    float SprintSpeed        = 700.f;

    UPROPERTY(EditDefaultsOnly, Category="Movement")
    float CrouchSpeed        = 200.f;

    // ── Blink System (for SCP-173) ──────────────────────────────────────
    UPROPERTY(BlueprintReadWrite, Category="SCP-173")
    float BlinkMeter         = 100.f;   // drains over time; 0 = forced blink
    bool  bIsBlinking        = false;
    float BlinkDrainRate     = 5.f;     // per second

    // ── Containment Equipment ───────────────────────────────────────────
    UPROPERTY(BlueprintReadWrite, Category="Equipment")
    int32 FoamCanisters      = 0;
    UPROPERTY(BlueprintReadWrite, Category="Equipment")
    int32 EMPGrenades        = 0;
    UPROPERTY(BlueprintReadWrite, Category="Equipment")
    int32 ContainmentNets    = 0;
    UPROPERTY(BlueprintReadWrite, Category="Equipment")
    bool  bHasAnomalyScanner = false;

    // ── Drowsiness (SCP-966) ────────────────────────────────────────────
    UPROPERTY(BlueprintReadWrite, Category="SCP-966")
    float DrowsinessLevel    = 0.f;

    // ── Camera ──────────────────────────────────────────────────────────
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category="Camera")
    class UCameraComponent* FPSCamera;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category="Camera")
    class USpringArmComponent* SpringArm;

public:
    // ── Input handlers ──────────────────────────────────────────────────
    void MoveForward(float Value);
    void MoveRight(float Value);
    void Turn(float Value);
    void LookUp(float Value);
    void StartSprint();
    void StopSprint();
    void StartCrouch();
    void StopCrouch();
    void StartADS();
    void StopADS();
    void FireWeapon();
    void StopFireWeapon();
    void Reload();
    void SwapWeapon();
    void ThrowGrenade();
    void UseEquipment();
    void ActivateGhostCloak();
    void ActivateMedKit();
    void Interact();
    void Blink(); // Forced or voluntary blink

    // ── Damage / Death ──────────────────────────────────────────────────
    UFUNCTION(BlueprintCallable)
    virtual float TakeDamage(float Damage, FDamageEvent const& DmgEvent,
                             AController* Instigator, AActor* DamageCauser) override;

    UFUNCTION(BlueprintCallable)
    void ApplyInfection(float InfectionStrength);

    UFUNCTION(BlueprintCallable)
    void ApplyOxygenDrain(float DrainRate);

    UFUNCTION(BlueprintCallable)
    void ApplyDrowsiness(float Amount);

    UFUNCTION(BlueprintCallable)
    void HealPlayer(float Amount);

    UFUNCTION(BlueprintCallable)
    void RestoreArmor(float Amount);

    UFUNCTION(NetMulticast, Reliable)
    void Multicast_Die();

    UFUNCTION(Server, Reliable)
    void Server_Respawn(); // Tau-5 only

    // ── XP / Rank ───────────────────────────────────────────────────────
    UFUNCTION(BlueprintCallable)
    void AddXP(int32 Amount);

    UFUNCTION(BlueprintCallable)
    void CheckRankUp();

    UFUNCTION(BlueprintCallable)
    bool HasClearance(int32 RequiredLevel) const;

    // ── Getters ─────────────────────────────────────────────────────────
    UFUNCTION(BlueprintPure) float GetHealth()      const { return Vitals.Health; }
    UFUNCTION(BlueprintPure) float GetArmor()       const { return Vitals.Armor; }
    UFUNCTION(BlueprintPure) float GetBlinkMeter()  const { return BlinkMeter; }
    UFUNCTION(BlueprintPure) bool  IsAlpha1()       const { return OperatorClass == EOperatorClass::Stealth; }
    UFUNCTION(BlueprintPure) bool  IsTau5()         const { return bIsTau5; }
    UFUNCTION(BlueprintPure) EMTFRank GetRank()     const { return CurrentRank; }

private:
    void TickBlinkMeter(float DeltaTime);
    void TickInfection(float DeltaTime);
    void TickOxygen(float DeltaTime);
    void TickDrowsiness(float DeltaTime);
    void TickStamina(float DeltaTime);
    void TickGhostCloak(float DeltaTime);
    bool bIsDead = false;
    FTimerHandle Tau5RespawnTimer;
    FTimerHandle BlinkForcedTimer;
};#include "Player/MTFCharacter.h"
#include "Weapons/WeaponBase.h"
#include "Systems/RankSystem.h"
#include "Systems/AlertSystem.h"
#include "Camera/CameraComponent.h"
#include "GameFramework/SpringArmComponent.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "Net/UnrealNetwork.h"
#include "Kismet/GameplayStatics.h"

AMTFCharacter::AMTFCharacter()
{
    PrimaryActorTick.bCanEverTick = true;
    bReplicates = true;

    SpringArm = CreateDefaultSubobject<USpringArmComponent>(TEXT("SpringArm"));
    SpringArm->SetupAttachment(RootComponent);
    SpringArm->bUsePawnControlRotation = true;

    FPSCamera = CreateDefaultSubobject<UCameraComponent>(TEXT("FPSCamera"));
    FPSCamera->SetupAttachment(SpringArm);

    GetCharacterMovement()->MaxWalkSpeed = WalkSpeed;
    GetCharacterMovement()->NavAgentProps.bCanCrouch = true;
}

void AMTFCharacter::BeginPlay()
{
    Super::BeginPlay();
}

void AMTFCharacter::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    TickBlinkMeter(DeltaTime);
    TickInfection(DeltaTime);
    TickOxygen(DeltaTime);
    TickDrowsiness(DeltaTime);
    TickStamina(DeltaTime);
    TickGhostCloak(DeltaTime);
}

void AMTFCharacter::SetupPlayerInputComponent(UInputComponent* Input)
{
    Super::SetupPlayerInputComponent(Input);
    Input->BindAxis("MoveForward",  this, &AMTFCharacter::MoveForward);
    Input->BindAxis("MoveRight",    this, &AMTFCharacter::MoveRight);
    Input->BindAxis("Turn",         this, &AMTFCharacter::Turn);
    Input->BindAxis("LookUp",       this, &AMTFCharacter::LookUp);
    Input->BindAction("Sprint",     IE_Pressed,  this, &AMTFCharacter::StartSprint);
    Input->BindAction("Sprint",     IE_Released, this, &AMTFCharacter::StopSprint);
    Input->BindAction("Crouch",     IE_Pressed,  this, &AMTFCharacter::StartCrouch);
    Input->BindAction("Crouch",     IE_Released, this, &AMTFCharacter::StopCrouch);
    Input->BindAction("ADS",        IE_Pressed,  this, &AMTFCharacter::StartADS);
    Input->BindAction("ADS",        IE_Released, this, &AMTFCharacter::StopADS);
    Input->BindAction("Fire",       IE_Pressed,  this, &AMTFCharacter::FireWeapon);
    Input->BindAction("Fire",       IE_Released, this, &AMTFCharacter::StopFireWeapon);
    Input->BindAction("Reload",     IE_Pressed,  this, &AMTFCharacter::Reload);
    Input->BindAction("SwapWeapon", IE_Pressed,  this, &AMTFCharacter::SwapWeapon);
    Input->BindAction("Grenade",    IE_Pressed,  this, &AMTFCharacter::ThrowGrenade);
    Input->BindAction("Equipment",  IE_Pressed,  this, &AMTFCharacter::UseEquipment);
    Input->BindAction("Ability",    IE_Pressed,  this, &AMTFCharacter::ActivateGhostCloak);
    Input->BindAction("Interact",   IE_Pressed,  this, &AMTFCharacter::Interact);
    Input->BindAction("Blink",      IE_Pressed,  this, &AMTFCharacter::Blink);
}

// ── Movement ────────────────────────────────────────────────────────────────
void AMTFCharacter::MoveForward(float Value)
{
    if (Value != 0.f)
        AddMovementInput(GetActorForwardVector(), Value);
}
void AMTFCharacter::MoveRight(float Value)
{
    if (Value != 0.f)
        AddMovementInput(GetActorRightVector(), Value);
}
void AMTFCharacter::Turn(float Value)   { AddControllerYawInput(Value); }
void AMTFCharacter::LookUp(float Value) { AddControllerPitchInput(Value); }

void AMTFCharacter::StartSprint()
{
    if (Vitals.Stamina > 0.f && !bIsADS)
    {
        bIsSprinting = true;
        GetCharacterMovement()->MaxWalkSpeed = SprintSpeed;
    }
}
void AMTFCharacter::StopSprint()
{
    bIsSprinting = false;
    GetCharacterMovement()->MaxWalkSpeed = WalkSpeed;
}
void AMTFCharacter::StartCrouch() { bIsCrouching = true;  Crouch(); }
void AMTFCharacter::StopCrouch()  { bIsCrouching = false; UnCrouch(); }
void AMTFCharacter::StartADS()    { bIsADS = true;  StopSprint(); }
void AMTFCharacter::StopADS()     { bIsADS = false; }

// ── Weapon Actions ───────────────────────────────────────────────────────────
void AMTFCharacter::FireWeapon()
{
    if (ActiveWeapon) ActiveWeapon->StartFire();
}
void AMTFCharacter::StopFireWeapon()
{
    if (ActiveWeapon) ActiveWeapon->StopFire();
}
void AMTFCharacter::Reload()
{
    if (ActiveWeapon) ActiveWeapon->Reload();
}
void AMTFCharacter::SwapWeapon()
{
    if (ActiveWeapon == PrimaryWeapon && SecondaryWeapon)
    {
        PrimaryWeapon->SetActorHiddenInGame(true);
        SecondaryWeapon->SetActorHiddenInGame(false);
        ActiveWeapon = SecondaryWeapon;
    }
    else if (PrimaryWeapon)
    {
        SecondaryWeapon->SetActorHiddenInGame(true);
        PrimaryWeapon->SetActorHiddenInGame(false);
        ActiveWeapon = PrimaryWeapon;
    }
}

// ── Blink System (SCP-173) ───────────────────────────────────────────────────
void AMTFCharacter::TickBlinkMeter(float DeltaTime)
{
    BlinkMeter = FMath::Clamp(BlinkMeter - BlinkDrainRate * DeltaTime, 0.f, 100.f);
    if (BlinkMeter <= 0.f)
        Blink(); // forced blink
}
void AMTFCharacter::Blink()
{
    bIsBlinking = true;
    BlinkMeter  = 100.f;
    // Notify SCP-173 AI that this player blinked via event dispatcher
    // Blueprint handles the screen-black flash
    GetWorldTimerManager().SetTimer(BlinkForcedTimer,
        [this](){ bIsBlinking = false; }, 0.15f, false);
}

// ── Infection (SCP-049 / SCP-008) ───────────────────────────────────────────
void AMTFCharacter::ApplyInfection(float Strength)
{
    if (bIsTau5) return; // Tau-5 immune
    Vitals.bIsInfected    = true;
    Vitals.InfectionTimer = 60.f * Strength; // seconds to full reanimation
}
void AMTFCharacter::TickInfection(float DeltaTime)
{
    if (!Vitals.bIsInfected) return;
    Vitals.InfectionTimer -= DeltaTime;
    Vitals.Health         -= 0.5f * DeltaTime; // slow damage
    if (Vitals.InfectionTimer <= 0.f)
    {
        // Trigger reanimation as SCP-049-2
        Multicast_Die();
    }
}

// ── Oxygen / SCP-911 atmosphere ──────────────────────────────────────────────
void AMTFCharacter::ApplyOxygenDrain(float DrainRate)
{
    if (bHazmatActive) return;
    Vitals.OxygenLevel = FMath::Clamp(Vitals.OxygenLevel - DrainRate, 0.f, 100.f);
    if (Vitals.OxygenLevel <= 0.f)
        TakeDamage(5.f, FDamageEvent(), nullptr, nullptr);
}
void AMTFCharacter::TickOxygen(float DeltaTime)
{
    if (!bHazmatActive)
        Vitals.OxygenLevel = FMath::Min(Vitals.OxygenLevel + 2.f * DeltaTime, 100.f);
}

// ── Drowsiness (SCP-966) ─────────────────────────────────────────────────────
void AMTFCharacter::ApplyDrowsiness(float Amount) { DrowsinessLevel = FMath::Min(DrowsinessLevel + Amount, 100.f); }
void AMTFCharacter::TickDrowsiness(float DeltaTime)
{
    if (DrowsinessLevel > 0.f)
        DrowsinessLevel = FMath::Max(DrowsinessLevel - 1.f * DeltaTime, 0.f);
    if (DrowsinessLevel >= 100.f)
        Multicast_Die(); // fell asleep — SCP-966 kills
}

// ── Stamina ──────────────────────────────────────────────────────────────────
void AMTFCharacter::TickStamina(float DeltaTime)
{
    if (bIsSprinting)
        Vitals.Stamina = FMath::Max(Vitals.Stamina - 10.f * DeltaTime, 0.f);
    else
        Vitals.Stamina = FMath::Min(Vitals.Stamina + 5.f * DeltaTime, Vitals.MaxStamina);

    if (Vitals.Stamina <= 0.f) StopSprint();
}

// ── Ghost Cloak (Alpha-1) ────────────────────────────────────────────────────
void AMTFCharacter::ActivateGhostCloak()
{
    if (OperatorClass != EOperatorClass::Stealth) return;
    if (GhostCloakCooldown > 0.f) return;
    bGhostCloakActive  = true;
    GhostCloakCooldown = 30.f;
    SetActorHiddenInGame(true); // full invisibility
    GetWorldTimerManager().SetTimer(FTimerHandle{}, [this](){
        bGhostCloakActive = false;
        SetActorHiddenInGame(false);
    }, GhostCloakDuration, false);
}
void AMTFCharacter::TickGhostCloak(float DeltaTime)
{
    if (GhostCloakCooldown > 0.f) GhostCloakCooldown -= DeltaTime;
}

// ── Damage & Death ───────────────────────────────────────────────────────────
float AMTFCharacter::TakeDamage(float Damage, FDamageEvent const& DmgEvent,
                                 AController* Instigator, AActor* DamageCauser)
{
    if (bIsDead) return 0.f;
    float Remaining = Damage;
    if (Vitals.Armor > 0.f)
    {
        float AbsorbedByArmor = FMath::Min(Vitals.Armor, Remaining * 0.6f);
        Vitals.Armor   -= AbsorbedByArmor;
        Remaining      -= AbsorbedByArmor;
    }
    Vitals.Health = FMath::Clamp(Vitals.Health - Remaining, 0.f, Vitals.MaxHealth);
    if (Vitals.Health <= 0.f) Multicast_Die();
    return Remaining;
}

void AMTFCharacter::HealPlayer(float Amount)
{
    Vitals.Health = FMath::Min(Vitals.Health + Amount, Vitals.MaxHealth);
}
void AMTFCharacter::RestoreArmor(float Amount)
{
    Vitals.Armor = FMath::Min(Vitals.Armor + Amount, Vitals.MaxArmor);
}

void AMTFCharacter::Multicast_Die_Implementation()
{
    if (bIsDead) return;
    bIsDead = true;

    if (bIsTau5)
    {
        // Tau-5: explode, then respawn after delay
        // Spawn explosion effect at location (Blueprint handles VFX)
        GetWorldTimerManager().SetTimer(Tau5RespawnTimer,
            this, &AMTFCharacter::Server_Respawn, Tau5RespawnCooldown, false);
    }
    else
    {
        // Normal death — ragdoll
        GetMesh()->SetSimulatePhysics(true);
        GetCharacterMovement()->DisableMovement();
    }
}

void AMTFCharacter::Server_Respawn_Implementation()
{
    if (!bIsTau5) return;
    bIsDead       = false;
    Vitals.Health = Vitals.MaxHealth;
    // Teleport to nearest respawn point
    TArray<AActor*> RespawnPoints;
    UGameplayStatics::GetAllActorsWithTag(GetWorld(), "RespawnPoint", RespawnPoints);
    if (RespawnPoints.Num() > 0)
    {
        SetActorLocation(RespawnPoints[0]->GetActorLocation());
        GetMesh()->SetSimulatePhysics(false);
        GetCharacterMovement()->SetMovementMode(MOVE_Walking);
    }
}

// ── XP & Rank ────────────────────────────────────────────────────────────────
void AMTFCharacter::AddXP(int32 Amount)
{
    XP += Amount;
    CheckRankUp();
}
void AMTFCharacter::CheckRankUp()
{
    URankSystem* RS = GetWorld()->GetGameInstance()->GetSubsystem<URankSystem>();
    if (RS) RS->CheckRankUp(this, XP, CurrentRank);
}
bool AMTFCharacter::HasClearance(int32 RequiredLevel) const
{
    return ClearanceLevel >= RequiredLevel;
}

// ── Equipment ────────────────────────────────────────────────────────────────
void AMTFCharacter::ThrowGrenade()  { /* Spawn grenade projectile */ }
void AMTFCharacter::UseEquipment()
{
    if (FoamCanisters > 0)
    {
        FoamCanisters--;
        // Spawn containment foam actor at crosshair hit
    }
    else if (EMPGrenades > 0)
    {
        EMPGrenades--;
        // Spawn EMP blast
    }
}
void AMTFCharacter::ActivateMedKit() { HealPlayer(50.f); }
void AMTFCharacter::Interact()
{
    // Line trace forward — interact with doors, containment panels, vehicles, etc.
    FHitResult Hit;
    FVector Start = FPSCamera->GetComponentLocation();
    FVector End   = Start + FPSCamera->GetForwardVector() * 250.f;
    if (GetWorld()->LineTraceSingleByChannel(Hit, Start, End, ECC_Visibility))
    {
        if (Hit.GetActor()) Hit.GetActor()->TakeDamage(0.f, FDamageEvent(), GetController(), this);
    }
}

void AMTFCharacter::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutProps) const
{
    Super::GetLifetimeReplicatedProps(OutProps);
    DOREPLIFETIME(AMTFCharacter, Vitals);
    DOREPLIFETIME(AMTFCharacter, CurrentRank);
    DOREPLIFETIME(AMTFCharacter, OperatorClass);
    DOREPLIFETIME(AMTFCharacter, XP);
    DOREPLIFETIME(AMTFCharacter, PrimaryWeapon);
    DOREPLIFETIME(AMTFCharacter, SecondaryWeapon);
    DOREPLIFETIME(AMTFCharacter, ActiveWeapon);
}#pragma once
#include "CoreMinimal.h"
#include "Subsystems/GameInstanceSubsystem.h"
#include "RankSystem.generated.h"

UENUM(BlueprintType)
enum class EMTFRank : uint8
{
    // Security
    SecurityRecruit      UMETA(DisplayName="Security Recruit"),
    SecurityGuard        UMETA(DisplayName="Security Guard"),
    SecurityCorporal     UMETA(DisplayName="Security Corporal"),
    SecurityLieutenant   UMETA(DisplayName="Security Lieutenant"),
    SecuritySergeant     UMETA(DisplayName="Security Sergeant"),
    SecurityMajor        UMETA(DisplayName="Security Major"),
    SecurityCaptain      UMETA(DisplayName="Security Captain"),
    SecurityChief        UMETA(DisplayName="Security Chief"),
    // MTF
    Private              UMETA(DisplayName="MTF Private"),
    Corporal             UMETA(DisplayName="MTF Corporal"),
    Sergeant             UMETA(DisplayName="MTF Sergeant"),
    Specialist           UMETA(DisplayName="MTF Specialist"),
    Captain              UMETA(DisplayName="MTF Captain"),
    Commander            UMETA(DisplayName="MTF Commander"),
    // Elite
    Nu7Operator          UMETA(DisplayName="Nu-7 Hammer Down"),
    Alpha1Agent          UMETA(DisplayName="Alpha-1 Red Right Hand"),
    Tau5Soldier          UMETA(DisplayName="Tau-5 Samsara")
};

USTRUCT(BlueprintType)
struct FRankData
{
    GENERATED_BODY()
    UPROPERTY(EditAnywhere, BlueprintReadWrite) EMTFRank Rank;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FString  DisplayName;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    XPRequired;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    ClearanceGranted;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FString  UnlockedAbility;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FString  WeaponSlotBonus;
};

UCLASS()
class CONTAINMENTPROTOCOL_API URankSystem : public UGameInstanceSubsystem
{
    GENERATED_BODY()

public:
    virtual void Initialize(FSubsystemCollectionBase& Collection) override;

    UFUNCTION(BlueprintCallable)
    void CheckRankUp(class AMTFCharacter* Character, int32 CurrentXP, EMTFRank& OutRank);

    UFUNCTION(BlueprintCallable)
    FRankData GetRankData(EMTFRank Rank) const;

    UFUNCTION(BlueprintCallable)
    FString GetRankDisplayName(EMTFRank Rank) const;

    UFUNCTION(BlueprintCallable)
    int32 GetXPForRank(EMTFRank Rank) const;

    UFUNCTION(BlueprintCallable)
    bool IsEliteRank(EMTFRank Rank) const;

    // XP rewards
    UFUNCTION(BlueprintCallable) int32 GetXPForKill()             const { return 100; }
    UFUNCTION(BlueprintCallable) int32 GetXPForContainment()      const { return 500; }
    UFUNCTION(BlueprintCallable) int32 GetXPForObjective()        const { return 250; }
    UFUNCTION(BlueprintCallable) int32 GetXPForSquadAssist()      const { return 75;  }
    UFUNCTION(BlueprintCallable) int32 GetXPForSCPNeutralize()    const { return 1000;}

private:
    TArray<FRankData> RankTable;
    void BuildRankTable();
};#pragma once
#include "CoreMinimal.h"
#include "Subsystems/GameInstanceSubsystem.h"
#include "RankSystem.generated.h"

UENUM(BlueprintType)
enum class EMTFRank : uint8
{
    // Security
    SecurityRecruit      UMETA(DisplayName="Security Recruit"),
    SecurityGuard        UMETA(DisplayName="Security Guard"),
    SecurityCorporal     UMETA(DisplayName="Security Corporal"),
    SecurityLieutenant   UMETA(DisplayName="Security Lieutenant"),
    SecuritySergeant     UMETA(DisplayName="Security Sergeant"),
    SecurityMajor        UMETA(DisplayName="Security Major"),
    SecurityCaptain      UMETA(DisplayName="Security Captain"),
    SecurityChief        UMETA(DisplayName="Security Chief"),
    // MTF
    Private              UMETA(DisplayName="MTF Private"),
    Corporal             UMETA(DisplayName="MTF Corporal"),
    Sergeant             UMETA(DisplayName="MTF Sergeant"),
    Specialist           UMETA(DisplayName="MTF Specialist"),
    Captain              UMETA(DisplayName="MTF Captain"),
    Commander            UMETA(DisplayName="MTF Commander"),
    // Elite
    Nu7Operator          UMETA(DisplayName="Nu-7 Hammer Down"),
    Alpha1Agent          UMETA(DisplayName="Alpha-1 Red Right Hand"),
    Tau5Soldier          UMETA(DisplayName="Tau-5 Samsara")
};

USTRUCT(BlueprintType)
struct FRankData
{
    GENERATED_BODY()
    UPROPERTY(EditAnywhere, BlueprintReadWrite) EMTFRank Rank;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FString  DisplayName;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    XPRequired;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    ClearanceGranted;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FString  UnlockedAbility;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FString  WeaponSlotBonus;
};

UCLASS()
class CONTAINMENTPROTOCOL_API URankSystem : public UGameInstanceSubsystem
{
    GENERATED_BODY()

public:
    virtual void Initialize(FSubsystemCollectionBase& Collection) override;

    UFUNCTION(BlueprintCallable)
    void CheckRankUp(class AMTFCharacter* Character, int32 CurrentXP, EMTFRank& OutRank);

    UFUNCTION(BlueprintCallable)
    FRankData GetRankData(EMTFRank Rank) const;

    UFUNCTION(BlueprintCallable)
    FString GetRankDisplayName(EMTFRank Rank) const;

    UFUNCTION(BlueprintCallable)
    int32 GetXPForRank(EMTFRank Rank) const;

    UFUNCTION(BlueprintCallable)
    bool IsEliteRank(EMTFRank Rank) const;

    // XP rewards
    UFUNCTION(BlueprintCallable) int32 GetXPForKill()             const { return 100; }
    UFUNCTION(BlueprintCallable) int32 GetXPForContainment()      const { return 500; }
    UFUNCTION(BlueprintCallable) int32 GetXPForObjective()        const { return 250; }
    UFUNCTION(BlueprintCallable) int32 GetXPForSquadAssist()      const { return 75;  }
    UFUNCTION(BlueprintCallable) int32 GetXPForSCPNeutralize()    const { return 1000;}

private:
    TArray<FRankData> RankTable;
    void BuildRankTable();
};#pragma once
#include "CoreMinimal.h"
#include "Subsystems/WorldSubsystem.h"
#include "AlertSystem.generated.h"

UENUM(BlueprintType)
enum class EAlertLevel : uint8
{
    Green  UMETA(DisplayName="1 - Green  (Routine)"),
    Blue   UMETA(DisplayName="2 - Blue   (Anomaly Detected)"),
    Orange UMETA(DisplayName="3 - Orange (Containment Breach)"),
    Red    UMETA(DisplayName="4 - Red    (Multiple Breaches)"),
    Black  UMETA(DisplayName="5 - Black  (Apollyon Event)")
};

DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(FOnAlertLevelChanged, EAlertLevel, OldLevel, EAlertLevel, NewLevel);

UCLASS()
class CONTAINMENTPROTOCOL_API UAlertSystem : public UWorldSubsystem
{
    GENERATED_BODY()

public:
    UPROPERTY(BlueprintAssignable)
    FOnAlertLevelChanged OnAlertLevelChanged;

    UFUNCTION(BlueprintCallable) void RaiseAlert(int32 Steps = 1);
    UFUNCTION(BlueprintCallable) void LowerAlert(int32 Steps = 1);
    UFUNCTION(BlueprintCallable) void SetAlertLevel(EAlertLevel NewLevel);
    UFUNCTION(BlueprintCallable) void TriggerBlackSky();  // SCP-911 Awakened Form
    UFUNCTION(BlueprintPure)     EAlertLevel GetAlertLevel() const { return CurrentLevel; }
    UFUNCTION(BlueprintPure)     int32 GetAlertLevelInt()   const { return (int32)CurrentLevel + 1; }
    UFUNCTION(BlueprintPure)     FString GetAlertDescription() const;
    UFUNCTION(BlueprintCallable) void ReportSCPBreach(FName SCPID);
    UFUNCTION(BlueprintCallable) void ReportContainmentSuccess(FName SCPID);

    // Events that raise alert
    void OnPlayerCausedDisturbance();
    void OnSCPKilledCivilian();
    void OnSiteSecurityKilled();
    void OnMultipleSCPsBreach();

private:
    EAlertLevel CurrentLevel = EAlertLevel::Green;
    int32 ActiveBreachCount  = 0;
    TArray<FName> ActiveBreaches;
    void ApplyAlertEffects(EAlertLevel Level);
    void SpawnResponseForLevel(EAlertLevel Level);
};#include "Systems/AlertSystem.h"
#include "Kismet/GameplayStatics.h"

void UAlertSystem::RaiseAlert(int32 Steps)
{
    int32 NewLevel = FMath::Clamp((int32)CurrentLevel + Steps, 0, 4);
    SetAlertLevel((EAlertLevel)NewLevel);
}
void UAlertSystem::LowerAlert(int32 Steps)
{
    int32 NewLevel = FMath::Clamp((int32)CurrentLevel - Steps, 0, 4);
    SetAlertLevel((EAlertLevel)NewLevel);
}
void UAlertSystem::SetAlertLevel(EAlertLevel NewLevel)
{
    if (NewLevel == CurrentLevel) return;
    EAlertLevel Old = CurrentLevel;
    CurrentLevel    = NewLevel;
    OnAlertLevelChanged.Broadcast(Old, NewLevel);
    ApplyAlertEffects(NewLevel);
    SpawnResponseForLevel(NewLevel);
    UE_LOG(LogTemp, Warning, TEXT("ALERT LEVEL CHANGED: %s"), *GetAlertDescription());
}
void UAlertSystem::TriggerBlackSky()
{
    SetAlertLevel(EAlertLevel::Black);
    // Trigger SCP-911 Awakened Form sequence
    // Blueprint handles sky change, storm effects, Gas Monster spawning
    UE_LOG(LogTemp, Error, TEXT("=== BLACK SKY EVENT INITIATED — SCP-911 AWAKENED FORM ==="));
}
void UAlertSystem::ReportSCPBreach(FName SCPID)
{
    if (!ActiveBreaches.Contains(SCPID))
    {
        ActiveBreaches.Add(SCPID);
        ActiveBreachCount++;
        if      (ActiveBreachCount == 1) RaiseAlert(1);
        else if (ActiveBreachCount == 2) RaiseAlert(1);
        else if (ActiveBreachCount >= 3) RaiseAlert(2);
    }
}
void UAlertSystem::ReportContainmentSuccess(FName SCPID)
{
    if (ActiveBreaches.Contains(SCPID))
    {
        ActiveBreaches.Remove(SCPID);
        ActiveBreachCount = FMath::Max(0, ActiveBreachCount - 1);
        if (ActiveBreachCount == 0) LowerAlert(1);
    }
}
FString UAlertSystem::GetAlertDescription() const
{
    switch (CurrentLevel)
    {
    case EAlertLevel::Green:  return "Level 1 — GREEN: Routine patrol. Standard security on post.";
    case EAlertLevel::Blue:   return "Level 2 — BLUE: Anomaly detected. MTF squad dispatched.";
    case EAlertLevel::Orange: return "Level 3 — ORANGE: Containment breach. Multi-squad + lockdown.";
    case EAlertLevel::Red:    return "Level 4 — RED: Multiple breaches. Nu-7 deployed. Evacuate.";
    case EAlertLevel::Black:  return "Level 5 — BLACK: APOLLYON EVENT. All forces engaged. O5 override.";
    }
    return "UNKNOWN";
}
void UAlertSystem::ApplyAlertEffects(EAlertLevel Level)
{
    // Blueprint / world-level effects triggered by level
    // Green  → normal ambient, guards on patrol
    // Blue   → alarm tones, MTF spawns
    // Orange → site lockdown blast doors close, red lighting
    // Red    → evacuation sirens, Nu-7 vehicles spawn
    // Black  → sky turns green-black, storm FX, SCP-911 sequence
}
void UAlertSystem::SpawnResponseForLevel(EAlertLevel Level)
{
    // Spawn appropriate AI responders
    switch (Level)
    {
    case EAlertLevel::Blue:   /* Spawn 4 MTF Private NPCs */     break;
    case EAlertLevel::Orange: /* Spawn MTF Captain squad x8 */   break;
    case EAlertLevel::Red:    /* Spawn Nu-7 APC + squad x12 */   break;
    case EAlertLevel::Black:  /* Spawn Omega-9 + Tau-5 */        break;
    default: break;
    }
}
void UAlertSystem::OnPlayerCausedDisturbance()  { RaiseAlert(1); }
void UAlertSystem::OnSCPKilledCivilian()        { RaiseAlert(1); }
void UAlertSystem::OnSiteSecurityKilled()       { if (ActiveBreachCount > 0) RaiseAlert(1); }
void UAlertSystem::OnMultipleSCPsBreach()       { RaiseAlert(2); }#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "WeaponBase.generated.h"

UENUM(BlueprintType)
enum class EWeaponType : uint8
{
    AssaultRifle, SMG, Shotgun, SniperRifle, LMG, Pistol,
    GrenadeLauncher, Launcher, Melee, Anomalous, ContainmentDevice
};

UENUM(BlueprintType)
enum class EFireMode : uint8 { Single, Burst, FullAuto };

USTRUCT(BlueprintType)
struct FWeaponStats
{
    GENERATED_BODY()
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    Damage          = 25.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    FireRate         = 600.f;  // RPM
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    Range            = 5000.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    ReloadTime       = 2.5f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    MagSize          = 30;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    CurrentAmmo      = 30;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    ReserveAmmo      = 120;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    HipfireSpread    = 3.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    ADSSpread        = 0.5f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    Recoil           = 1.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool     bSuppressed      = false;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool     bInfiniteAmmo    = false; // SCP-127
    UPROPERTY(EditAnywhere, BlueprintReadWrite) EFireMode FireMode        = EFireMode::FullAuto;
};

UCLASS(Abstract)
class CONTAINMENTPROTOCOL_API AWeaponBase : public AActor
{
    GENERATED_BODY()

public:
    AWeaponBase();
    virtual void BeginPlay() override;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Weapon")
    FString WeaponName = "Unknown Weapon";

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Weapon")
    EWeaponType WeaponType = EWeaponType::AssaultRifle;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Weapon")
    FWeaponStats Stats;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category="Weapon")
    USkeletalMeshComponent* WeaponMesh;

    // ── Core actions ──────────────────────────────────────────────────
    UFUNCTION(BlueprintCallable) virtual void StartFire();
    UFUNCTION(BlueprintCallable) virtual void StopFire();
    UFUNCTION(BlueprintCallable) virtual void Reload();
    UFUNCTION(BlueprintCallable) virtual void Fire();

    // ── State ─────────────────────────────────────────────────────────
    UFUNCTION(BlueprintPure) bool CanFire()    const;
    UFUNCTION(BlueprintPure) bool IsReloading()const { return bIsReloading; }
    UFUNCTION(BlueprintPure) int32 GetAmmo()   const { return Stats.CurrentAmmo; }

protected:
    bool bIsFiring     = false;
    bool bIsReloading  = false;
    FTimerHandle FireTimer;
    FTimerHandle ReloadTimer;

    virtual void PerformLineTrace();
    virtual void ApplyDamageToTarget(AActor* Target, float Dmg);
    void PlayFireEffects(); // Sound + muzzle flash
    void HandleRecoil();
    float GetCurrentSpread() const;
};

// ──────────────────────────────────────────────────────────────────────────────
// Concrete weapon classes
// ──────────────────────────────────────────────────────────────────────────────

UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M4A1       : public AWeaponBase { GENERATED_BODY() public: AWeapon_M4A1(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_HK416      : public AWeaponBase { GENERATED_BODY() public: AWeapon_HK416(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SCARH      : public AWeaponBase { GENERATED_BODY() public: AWeapon_SCARH(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_MP5K       : public AWeaponBase { GENERATED_BODY() public: AWeapon_MP5K(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_P90        : public AWeaponBase { GENERATED_BODY() public: AWeapon_P90(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Vector     : public AWeaponBase { GENERATED_BODY() public: AWeapon_Vector(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M249       : public AWeaponBase { GENERATED_BODY() public: AWeapon_M249(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M60E4      : public AWeaponBase { GENERATED_BODY() public: AWeapon_M60E4(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Remington870: public AWeaponBase { GENERATED_BODY() public: AWeapon_Remington870(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SPAS12     : public AWeaponBase { GENERATED_BODY() public: AWeapon_SPAS12(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_AA12       : public AWeaponBase { GENERATED_BODY() public: AWeapon_AA12(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SR25       : public AWeaponBase { GENERATED_BODY() public: AWeapon_SR25(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Glock17    : public AWeaponBase { GENERATED_BODY() public: AWeapon_Glock17(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_DesertEagle: public AWeaponBase { GENERATED_BODY() public: AWeapon_DesertEagle(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Mk23SOCOM  : public AWeaponBase { GENERATED_BODY() public: AWeapon_Mk23SOCOM(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M32GL      : public AWeaponBase { GENERATED_BODY() public: AWeapon_M32GL(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Javelin    : public AWeaponBase { GENERATED_BODY() public: AWeapon_Javelin(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Railgun    : public AWeaponBase { GENERATED_BODY() public: AWeapon_Railgun(); };  // Tau-5
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SCP127     : public AWeaponBase { GENERATED_BODY() public: AWeapon_SCP127(); };  // Alpha-1
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_ContainmentDart : public AWeaponBase { GENERATED_BODY() public: AWeapon_ContainmentDart(); };#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "WeaponBase.generated.h"

UENUM(BlueprintType)
enum class EWeaponType : uint8
{
    AssaultRifle, SMG, Shotgun, SniperRifle, LMG, Pistol,
    GrenadeLauncher, Launcher, Melee, Anomalous, ContainmentDevice
};

UENUM(BlueprintType)
enum class EFireMode : uint8 { Single, Burst, FullAuto };

USTRUCT(BlueprintType)
struct FWeaponStats
{
    GENERATED_BODY()
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    Damage          = 25.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    FireRate         = 600.f;  // RPM
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    Range            = 5000.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    ReloadTime       = 2.5f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    MagSize          = 30;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    CurrentAmmo      = 30;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    ReserveAmmo      = 120;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    HipfireSpread    = 3.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    ADSSpread        = 0.5f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    Recoil           = 1.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool     bSuppressed      = false;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool     bInfiniteAmmo    = false; // SCP-127
    UPROPERTY(EditAnywhere, BlueprintReadWrite) EFireMode FireMode        = EFireMode::FullAuto;
};

UCLASS(Abstract)
class CONTAINMENTPROTOCOL_API AWeaponBase : public AActor
{
    GENERATED_BODY()

public:
    AWeaponBase();
    virtual void BeginPlay() override;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Weapon")
    FString WeaponName = "Unknown Weapon";

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Weapon")
    EWeaponType WeaponType = EWeaponType::AssaultRifle;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Weapon")
    FWeaponStats Stats;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category="Weapon")
    USkeletalMeshComponent* WeaponMesh;

    // ── Core actions ──────────────────────────────────────────────────
    UFUNCTION(BlueprintCallable) virtual void StartFire();
    UFUNCTION(BlueprintCallable) virtual void StopFire();
    UFUNCTION(BlueprintCallable) virtual void Reload();
    UFUNCTION(BlueprintCallable) virtual void Fire();

    // ── State ─────────────────────────────────────────────────────────
    UFUNCTION(BlueprintPure) bool CanFire()    const;
    UFUNCTION(BlueprintPure) bool IsReloading()const { return bIsReloading; }
    UFUNCTION(BlueprintPure) int32 GetAmmo()   const { return Stats.CurrentAmmo; }

protected:
    bool bIsFiring     = false;
    bool bIsReloading  = false;
    FTimerHandle FireTimer;
    FTimerHandle ReloadTimer;

    virtual void PerformLineTrace();
    virtual void ApplyDamageToTarget(AActor* Target, float Dmg);
    void PlayFireEffects(); // Sound + muzzle flash
    void HandleRecoil();
    float GetCurrentSpread() const;
};

// ──────────────────────────────────────────────────────────────────────────────
// Concrete weapon classes
// ──────────────────────────────────────────────────────────────────────────────

UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M4A1       : public AWeaponBase { GENERATED_BODY() public: AWeapon_M4A1(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_HK416      : public AWeaponBase { GENERATED_BODY() public: AWeapon_HK416(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SCARH      : public AWeaponBase { GENERATED_BODY() public: AWeapon_SCARH(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_MP5K       : public AWeaponBase { GENERATED_BODY() public: AWeapon_MP5K(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_P90        : public AWeaponBase { GENERATED_BODY() public: AWeapon_P90(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Vector     : public AWeaponBase { GENERATED_BODY() public: AWeapon_Vector(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M249       : public AWeaponBase { GENERATED_BODY() public: AWeapon_M249(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M60E4      : public AWeaponBase { GENERATED_BODY() public: AWeapon_M60E4(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Remington870: public AWeaponBase { GENERATED_BODY() public: AWeapon_Remington870(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SPAS12     : public AWeaponBase { GENERATED_BODY() public: AWeapon_SPAS12(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_AA12       : public AWeaponBase { GENERATED_BODY() public: AWeapon_AA12(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SR25       : public AWeaponBase { GENERATED_BODY() public: AWeapon_SR25(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Glock17    : public AWeaponBase { GENERATED_BODY() public: AWeapon_Glock17(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_DesertEagle: public AWeaponBase { GENERATED_BODY() public: AWeapon_DesertEagle(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Mk23SOCOM  : public AWeaponBase { GENERATED_BODY() public: AWeapon_Mk23SOCOM(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M32GL      : public AWeaponBase { GENERATED_BODY() public: AWeapon_M32GL(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Javelin    : public AWeaponBase { GENERATED_BODY() public: AWeapon_Javelin(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Railgun    : public AWeaponBase { GENERATED_BODY() public: AWeapon_Railgun(); };  // Tau-5
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SCP127     : public AWeaponBase { GENERATED_BODY() public: AWeapon_SCP127(); };  // Alpha-1
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_ContainmentDart : public AWeaponBase { GENERATED_BODY() public: AWeapon_ContainmentDart(); };#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "WeaponBase.generated.h"

UENUM(BlueprintType)
enum class EWeaponType : uint8
{
    AssaultRifle, SMG, Shotgun, SniperRifle, LMG, Pistol,
    GrenadeLauncher, Launcher, Melee, Anomalous, ContainmentDevice
};

UENUM(BlueprintType)
enum class EFireMode : uint8 { Single, Burst, FullAuto };

USTRUCT(BlueprintType)
struct FWeaponStats
{
    GENERATED_BODY()
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    Damage          = 25.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    FireRate         = 600.f;  // RPM
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    Range            = 5000.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    ReloadTime       = 2.5f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    MagSize          = 30;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    CurrentAmmo      = 30;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32    ReserveAmmo      = 120;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    HipfireSpread    = 3.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    ADSSpread        = 0.5f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) float    Recoil           = 1.f;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool     bSuppressed      = false;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool     bInfiniteAmmo    = false; // SCP-127
    UPROPERTY(EditAnywhere, BlueprintReadWrite) EFireMode FireMode        = EFireMode::FullAuto;
};

UCLASS(Abstract)
class CONTAINMENTPROTOCOL_API AWeaponBase : public AActor
{
    GENERATED_BODY()

public:
    AWeaponBase();
    virtual void BeginPlay() override;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Weapon")
    FString WeaponName = "Unknown Weapon";

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Weapon")
    EWeaponType WeaponType = EWeaponType::AssaultRifle;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Weapon")
    FWeaponStats Stats;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category="Weapon")
    USkeletalMeshComponent* WeaponMesh;

    // ── Core actions ──────────────────────────────────────────────────
    UFUNCTION(BlueprintCallable) virtual void StartFire();
    UFUNCTION(BlueprintCallable) virtual void StopFire();
    UFUNCTION(BlueprintCallable) virtual void Reload();
    UFUNCTION(BlueprintCallable) virtual void Fire();

    // ── State ─────────────────────────────────────────────────────────
    UFUNCTION(BlueprintPure) bool CanFire()    const;
    UFUNCTION(BlueprintPure) bool IsReloading()const { return bIsReloading; }
    UFUNCTION(BlueprintPure) int32 GetAmmo()   const { return Stats.CurrentAmmo; }

protected:
    bool bIsFiring     = false;
    bool bIsReloading  = false;
    FTimerHandle FireTimer;
    FTimerHandle ReloadTimer;

    virtual void PerformLineTrace();
    virtual void ApplyDamageToTarget(AActor* Target, float Dmg);
    void PlayFireEffects(); // Sound + muzzle flash
    void HandleRecoil();
    float GetCurrentSpread() const;
};

// ──────────────────────────────────────────────────────────────────────────────
// Concrete weapon classes
// ──────────────────────────────────────────────────────────────────────────────

UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M4A1       : public AWeaponBase { GENERATED_BODY() public: AWeapon_M4A1(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_HK416      : public AWeaponBase { GENERATED_BODY() public: AWeapon_HK416(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SCARH      : public AWeaponBase { GENERATED_BODY() public: AWeapon_SCARH(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_MP5K       : public AWeaponBase { GENERATED_BODY() public: AWeapon_MP5K(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_P90        : public AWeaponBase { GENERATED_BODY() public: AWeapon_P90(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Vector     : public AWeaponBase { GENERATED_BODY() public: AWeapon_Vector(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M249       : public AWeaponBase { GENERATED_BODY() public: AWeapon_M249(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M60E4      : public AWeaponBase { GENERATED_BODY() public: AWeapon_M60E4(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Remington870: public AWeaponBase { GENERATED_BODY() public: AWeapon_Remington870(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SPAS12     : public AWeaponBase { GENERATED_BODY() public: AWeapon_SPAS12(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_AA12       : public AWeaponBase { GENERATED_BODY() public: AWeapon_AA12(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SR25       : public AWeaponBase { GENERATED_BODY() public: AWeapon_SR25(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Glock17    : public AWeaponBase { GENERATED_BODY() public: AWeapon_Glock17(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_DesertEagle: public AWeaponBase { GENERATED_BODY() public: AWeapon_DesertEagle(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Mk23SOCOM  : public AWeaponBase { GENERATED_BODY() public: AWeapon_Mk23SOCOM(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_M32GL      : public AWeaponBase { GENERATED_BODY() public: AWeapon_M32GL(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Javelin    : public AWeaponBase { GENERATED_BODY() public: AWeapon_Javelin(); };
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_Railgun    : public AWeaponBase { GENERATED_BODY() public: AWeapon_Railgun(); };  // Tau-5
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_SCP127     : public AWeaponBase { GENERATED_BODY() public: AWeapon_SCP127(); };  // Alpha-1
UCLASS() class CONTAINMENTPROTOCOL_API AWeapon_ContainmentDart : public AWeaponBase { GENERATED_BODY() public: AWeapon_ContainmentDart(); };#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "SCPBase.generated.h"

UENUM(BlueprintType)
enum class ESCPClass : uint8 { Safe, Euclid, Keter, Apollyon };

UENUM(BlueprintType)
enum class ESCPState : uint8
{
    Idle, Patrolling, Alerted, Chasing, Attacking, Contained, Dead, SpecialState
};

UCLASS(Abstract)
class CONTAINMENTPROTOCOL_API ASCPBase : public ACharacter
{
    GENERATED_BODY()

public:
    ASCPBase();

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="SCP") FName    SCPID;
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="SCP") FString  SCPName;
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="SCP") ESCPClass ObjectClass  = ESCPClass::Euclid;
    UPROPERTY(Replicated,  BlueprintReadWrite, Category="SCP") float     Health        = 1000.f;
    UPROPERTY(EditAnywhere,BlueprintReadWrite, Category="SCP") float     MaxHealth     = 1000.f;
    UPROPERTY(Replicated,  BlueprintReadWrite, Category="SCP") ESCPState CurrentState  = ESCPState::Idle;
    UPROPERTY(EditAnywhere,BlueprintReadWrite, Category="SCP") float     DetectionRange= 1500.f;
    UPROPERTY(EditAnywhere,BlueprintReadWrite, Category="SCP") float     AttackRange   = 150.f;
    UPROPERTY(EditAnywhere,BlueprintReadWrite, Category="SCP") float     AttackDamage  = 50.f;
    UPROPERTY(EditAnywhere,BlueprintReadWrite, Category="SCP") bool      bCanBeKilled  = true;
    UPROPERTY(EditAnywhere,BlueprintReadWrite, Category="SCP") bool      bRegenHealth  = false;
    UPROPERTY(EditAnywhere,BlueprintReadWrite, Category="SCP") float     RegenRate     = 0.f;

    UFUNCTION(BlueprintCallable) virtual void OnContained();
    UFUNCTION(BlueprintCallable) virtual void OnBreach();
    UFUNCTION(BlueprintCallable) virtual void PerformSpecialAbility();
    UFUNCTION(BlueprintCallable) virtual bool CanBeContainedBy(class AMTFCharacter* Agent);

    virtual float TakeDamage(float Damage, FDamageEvent const& DmgEvent,
                             AController* Instigator, AActor* DamageCauser) override;

protected:
    virtual void BeginPlay() override;
    virtual void Tick(float DeltaTime) override;
    UFUNCTION(BlueprintCallable) virtual void UpdateAI(float DeltaTime);
    UFUNCTION(BlueprintCallable) virtual void Die();
    UFUNCTION(BlueprintCallable) AMTFCharacter* FindNearestPlayer() const;
    UFUNCTION(BlueprintCallable) TArray<AMTFCharacter*> FindAllPlayersInRange(float Range) const;

    UPROPERTY() class AAIController* AIController;
    bool bIsContained = false;
};#pragma once
#include "SCPs/SCPBase.h"
#include "SCP_173.generated.h"

// SCP-173 "The Sculpture"
// Rules: Cannot move while ANY player is looking at it.
//        Teleports behind players when unobserved. Instant neck snap on contact.

UCLASS()
class CONTAINMENTPROTOCOL_API ASCP_173 : public ASCPBase
{
    GENERATED_BODY()
public:
    ASCP_173();

protected:
    virtual void BeginPlay() override;
    virtual void Tick(float DeltaTime) override;
    virtual void UpdateAI(float DeltaTime) override;
    virtual void PerformSpecialAbility() override; // Neck snap

private:
    // Returns true if ANY player is looking at this actor
    bool IsObservedByAnyPlayer() const;
    bool IsInLineOfSight(class AMTFCharacter* Player) const;

    // Teleport directly behind nearest blinking player
    void TeleportBehindTarget(AMTFCharacter* Target);
    void NeckSnap(AMTFCharacter* Target);

    float TeleportSpeed = 999.f;    // "instant" when unobserved
    float TimeUnobserved = 0.f;
    float TeleportCooldown = 0.f;
    bool  bFrozen = false;          // true = at least one player watching
};#include "SCPs/SCP_173.h"
#include "Player/MTFCharacter.h"
#include "Kismet/GameplayStatics.h"
#include "GameFramework/CharacterMovementComponent.h"

ASCP_173::ASCP_173()
{
    SCPID        = "SCP-173";
    SCPName      = "The Sculpture";
    ObjectClass  = ESCPClass::Euclid;
    MaxHealth    = 99999.f;   // effectively indestructible — contained not killed
    Health       = MaxHealth;
    bCanBeKilled = false;
    AttackDamage = 99999.f;   // neck snap = instant death
    AttackRange  = 120.f;
    GetCharacterMovement()->MaxWalkSpeed = 600.f;
}

void ASCP_173::BeginPlay()
{
    Super::BeginPlay();
}

void ASCP_173::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    UpdateAI(DeltaTime);
    if (TeleportCooldown > 0.f) TeleportCooldown -= DeltaTime;
}

void ASCP_173::UpdateAI(float DeltaTime)
{
    bFrozen = IsObservedByAnyPlayer();

    if (bFrozen)
    {
        // Completely stop movement
        GetCharacterMovement()->StopMovementImmediately();
        TimeUnobserved = 0.f;
        return;
    }

    // Unobserved: hunt nearest player
    TimeUnobserved += DeltaTime;
    AMTFCharacter* Target = FindNearestPlayer();
    if (!Target) return;

    float DistToTarget = FVector::Dist(GetActorLocation(), Target->GetActorLocation());

    // If within attack range: kill
    if (DistToTarget <= AttackRange)
    {
        NeckSnap(Target);
        return;
    }

    // If player is blinking: teleport right behind them
    if (Target->GetBlinkMeter() <= 5.f && TeleportCooldown <= 0.f)
    {
        TeleportBehindTarget(Target);
        return;
    }

    // Move toward target at extreme speed
    FVector Dir = (Target->GetActorLocation() - GetActorLocation()).GetSafeNormal();
    AddMovementInput(Dir, 1.0f);
    GetCharacterMovement()->MaxWalkSpeed = 600.f;
}

bool ASCP_173::IsObservedByAnyPlayer() const
{
    TArray<AActor*> Players;
    UGameplayStatics::GetAllActorsOfClass(GetWorld(), AMTFCharacter::StaticClass(), Players);
    for (AActor* P : Players)
    {
        if (IsInLineOfSight(Cast<AMTFCharacter>(P))) return true;
    }
    return false;
}

bool ASCP_173::IsInLineOfSight(AMTFCharacter* Player) const
{
    if (!Player) return false;
    UCameraComponent* Cam = Player->FindComponentByClass<UCameraComponent>();
    if (!Cam) return false;

    FVector CamLoc   = Cam->GetComponentLocation();
    FVector CamFwd   = Cam->GetForwardVector();
    FVector ToSCP    = (GetActorLocation() - CamLoc).GetSafeNormal();
    float   DotProd  = FVector::DotProduct(CamFwd, ToSCP);

    if (DotProd < 0.3f) return false; // outside FOV ~72 degrees

    // Line trace check — no wall in between
    FHitResult Hit;
    FCollisionQueryParams Params;
    Params.AddIgnoredActor(Player);
    if (GetWorld()->LineTraceSingleByChannel(Hit, CamLoc, GetActorLocation(), ECC_Visibility, Params))
        return Hit.GetActor() == this;

    return false;
}

void ASCP_173::TeleportBehindTarget(AMTFCharacter* Target)
{
    if (!Target) return;
    FVector Behind = Target->GetActorLocation() - Target->GetActorForwardVector() * 100.f;
    Behind.Z = Target->GetActorLocation().Z;
    SetActorLocation(Behind, false, nullptr, ETeleportType::TeleportPhysics);
    TeleportCooldown = 2.f;
}

void ASCP_173::NeckSnap(AMTFCharacter* Target)
{
    if (!Target) return;
    // Instant kill — bypasses armor
    UGameplayStatics::ApplyDamage(Target, 99999.f, nullptr, this, UDamageType::StaticClass());
}

void ASCP_173::PerformSpecialAbility()
{
    AMTFCharacter* Target = FindNearestPlayer();
    if (Target && !bFrozen) NeckSnap(Target);
}#pragma once
#include "SCPs/SCPBase.h"
#include "SCP_096.generated.h"

UENUM(BlueprintType)
enum class E096State : uint8 { Docile, Crying, Enraged, Returning };

UCLASS()
class CONTAINMENTPROTOCOL_API ASCP_096 : public ASCPBase
{
    GENERATED_BODY()
public:
    ASCP_096();

protected:
    virtual void Tick(float DeltaTime) override;
    virtual void UpdateAI(float DeltaTime) override;
    virtual void PerformSpecialAbility() override;

public:
    // Called when any player looks at SCP-096's face
    UFUNCTION(BlueprintCallable) void OnFaceViewed(class AMTFCharacter* Viewer);
    UFUNCTION(BlueprintPure)     bool IsEnraged() const { return State096 == E096State::Enraged; }
    UFUNCTION(BlueprintPure)     E096State GetState096() const { return State096; }

private:
    E096State State096 = E096State::Docile;
    TArray<AMTFCharacter*> TargetQueue;  // all players who looked at the face
    AMTFCharacter* CurrentTarget = nullptr;
    float CryingTimer     = 0.f;
    float CryingDuration  = 5.f;   // seconds of crying before rage sprint
    float RageSpeed       = 9000.f;// Mach 1 approximation in cm/s

    void EnterCrying(AMTFCharacter* Trigger);
    void EnterRage();
    void KillTarget(AMTFCharacter* Target);
    void ReturnToDocile();

    // Returns true if THIS player has SCP-096's face in their FOV
    bool PlayerViewingFace(AMTFCharacter* Player) const;
};#include "SCPs/SCP_096.h"
#include "Player/MTFCharacter.h"
#include "Kismet/GameplayStatics.h"
#include "GameFramework/CharacterMovementComponent.h"

ASCP_096::ASCP_096()
{
    SCPID        = "SCP-096";
    SCPName      = "The Shy Guy";
    ObjectClass  = ESCPClass::Keter;
    MaxHealth    = 500.f;
    Health       = MaxHealth;
    bCanBeKilled = false;
    AttackDamage = 99999.f;
    GetCharacterMovement()->MaxWalkSpeed = 100.f; // slow when docile
}

void ASCP_096::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    UpdateAI(DeltaTime);

    // Continuously scan all players — if any look at the face, trigger
    if (State096 == E096State::Docile || State096 == E096State::Crying)
    {
        TArray<AActor*> Players;
        UGameplayStatics::GetAllActorsOfClass(GetWorld(), AMTFCharacter::StaticClass(), Players);
        for (AActor* P : Players)
        {
            AMTFCharacter* Player = Cast<AMTFCharacter>(P);
            if (Player && PlayerViewingFace(Player))
                OnFaceViewed(Player);
        }
    }
}

void ASCP_096::UpdateAI(float DeltaTime)
{
    switch (State096)
    {
    case E096State::Docile:
        GetCharacterMovement()->StopMovementImmediately();
        break;

    case E096State::Crying:
        CryingTimer += DeltaTime;
        GetCharacterMovement()->StopMovementImmediately();
        if (CryingTimer >= CryingDuration) EnterRage();
        break;

    case E096State::Enraged:
        if (!CurrentTarget) { ReturnToDocile(); return; }
        {
            float Dist = FVector::Dist(GetActorLocation(), CurrentTarget->GetActorLocation());
            if (Dist <= AttackRange)
            {
                KillTarget(CurrentTarget);
                TargetQueue.Remove(CurrentTarget);
                CurrentTarget = TargetQueue.Num() > 0 ? TargetQueue[0] : nullptr;
                if (!CurrentTarget) ReturnToDocile();
            }
            else
            {
                FVector Dir = (CurrentTarget->GetActorLocation() - GetActorLocation()).GetSafeNormal();
                AddMovementInput(Dir, 1.f);
                // Destroy walls in path (Chaos Destruction in UE5)
            }
        }
        break;

    case E096State::Returning:
        // Walk back to original idle position, crouch, return to docile
        ReturnToDocile();
        break;
    }
}

void ASCP_096::OnFaceViewed(AMTFCharacter* Viewer)
{
    if (!Viewer) return;
    if (!TargetQueue.Contains(Viewer))
    {
        TargetQueue.Add(Viewer);
        // Warn player with red screen flash (Blueprint)
    }
    if (State096 == E096State::Docile) EnterCrying(Viewer);
}

void ASCP_096::EnterCrying(AMTFCharacter* Trigger)
{
    State096     = E096State::Crying;
    CryingTimer  = 0.f;
    // Play crying audio, hands on face animation
}

void ASCP_096::EnterRage()
{
    State096 = E096State::Enraged;
    if (TargetQueue.Num() > 0) CurrentTarget = TargetQueue[0];
    GetCharacterMovement()->MaxWalkSpeed = RageSpeed;
    // Play SCREAMING audio, screen shake for all players in range
}

void ASCP_096::KillTarget(AMTFCharacter* Target)
{
    if (!Target) return;
    UGameplayStatics::ApplyDamage(Target, 99999.f, nullptr, this, UDamageType::StaticClass());
}

void ASCP_096::ReturnToDocile()
{
    State096 = E096State::Docile;
    TargetQueue.Empty();
    CurrentTarget = nullptr;
    GetCharacterMovement()->MaxWalkSpeed = 100.f;
    CryingTimer = 0.f;
}

bool ASCP_096::PlayerViewingFace(AMTFCharacter* Player) const
{
    if (!Player) return false;
    UCameraComponent* Cam = Player->FindComponentByClass<UCameraComponent>();
    if (!Cam) return false;

    FVector ToSCP096   = (GetActorLocation() - Cam->GetComponentLocation()).GetSafeNormal();
    float   Dot        = FVector::DotProduct(Cam->GetForwardVector(), ToSCP096);
    if (Dot < 0.5f) return false; // not looking in SCP-096 direction

    // Check if facing toward SCP-096 face specifically (front of mesh)
    FVector FaceDir    = GetActorForwardVector();
    float   FaceDot    = FVector::DotProduct(FaceDir, ToSCP096 * -1.f);
    return FaceDot > 0.3f; // face is visible to player
}

void ASCP_096::PerformSpecialAbility()
{
    if (TargetQueue.Num() > 0 && State096 == E096State::Docile)
        EnterCrying(TargetQueue[0]);
}#pragma once
#include "SCPs/SCPBase.h"
#include "SCP_049.generated.h"

UCLASS()
class CONTAINMENTPROTOCOL_API ASCP_049 : public ASCPBase
{
    GENERATED_BODY()
public:
    ASCP_049();

protected:
    virtual void Tick(float DeltaTime) override;
    virtual void UpdateAI(float DeltaTime) override;
    virtual void PerformSpecialAbility() override;

private:
    void TouchKill(AMTFCharacter* Target);
    void ReanimateCorpse(FVector Location);
    float TouchCooldown = 0.f;

    // Spawned zombie subclass
    UPROPERTY(EditDefaultsOnly)
    TSubclassOf<class ASCP_049_2> ZombieClass;
};

// SCP-049-2: reanimated zombie soldiers
UCLASS()
class CONTAINMENTPROTOCOL_API ASCP_049_2 : public ASCPBase
{
    GENERATED_BODY()
public:
    ASCP_049_2();
protected:
    virtual void UpdateAI(float DeltaTime) override;
private:
    void GrabPlayer(AMTFCharacter* Target);
    float GrabCooldown = 0.f;
