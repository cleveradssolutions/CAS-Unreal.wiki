> [!WARNING]
> Wiki documentation is being updated.

CleverAdsSolutions enables you to access detailed information for each impression through the impressions callback APIs. The information includes, for example, which demand source served the ad, the expected or exact revenue associated with it. In addition, it contains granular details to allow you to analyze and, ultimately, optimize user acquisition strategies.

## Ad Impression

Each ad format has a callback to receive an `FCASImpressionInfo` structure with all the info about current impression.
The code below demonstrates how to handle impression events for Interstitial ad:

![2023-02-05-16-24-30_CASDemoWidget](https://user-images.githubusercontent.com/9094898/216818788-d62637a9-8dda-4d92-8713-1786272c4b16.png)
```cpp

// ------- .h

#include "CleverAdsSolutions/CASDefines.h"
// Other includes

UCLASS()
class AMyActor : AActor
{
  GENERATED_BODY()

  virtual void BeginPlay() override;

  UFUNCTION()
  void OnInterstitialShown(FCASImpressionInfo Impression);

  // ...
};

// ------- .cpp

// Other includes
#include "CleverAdsSolutions/CASSubsystem.h"

void AMyActor::BeginPlay()
{
  Super::BeginPlay();

  UCAS::Get(this)->GetRewardedInterface()->OnShown.AddDynamic(this, &AMyActor::OnInterstitialShown);
}

void AMyActor::OnInterstitialShown(FCASImpressionInfo Impression)
{
  UE_LOG(LogTemp, Log, TEXT("Ad shown from network: %s with CPM: %f$"), *Impression.Network, Impression.RevenueCPM);
}

```