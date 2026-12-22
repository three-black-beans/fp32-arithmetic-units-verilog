작성 2023-01-25 11:48 KST · 수정 2026-12-22 16:38 KST

# 32비트 부동소수점 연산기 (Verilog)

IEEE 754 단정밀도(32비트) 부동소수점 수의 덧셈·뺄셈, 곱셈, 나눗셈 연산기를 Verilog로 설계했다. 2023년 1월 학부 대회 프로젝트이며 대상 보드는 Zybo Z7-20이다. 세 연산기는 클록마다 결과 레지스터를 갱신하고 `reset_n`(active-low, 비동기)으로 초기화한다.

## 연산기

소스는 `floating_point_number_calculator/`에 있다. 입력 `A`, `B`와 출력 `result`는 모두 단정밀도 비트열(부호 1비트, 지수 8비트, 가수 23비트)이다.

| 파일 | 모듈 | 동작 |
|---|---|---|
| `Fadder_Fsubtractor.v` | `Fadder_Fsubtractor` | `IsSub`=0이면 A+B, 1이면 A−B. 절댓값이 큰 쪽을 기준으로 작은 쪽 가수를 지수 차이만큼 밀어 정렬하고, 더하거나 뺀 뒤 다시 정규화한다. 정규화를 `while` 루프로 쓴 동작 모델이다. |
| `Fadder_Fsubtractor_synth.v` | `Fadder_Fsubtractor` | 정규화 루프를 합성할 수 있게 바꾼 버전 |
| `Fadder_Fsubtractor_synth_v2.v` | `Fadder_Fsubtractor` | 합성 버전에서 레지스터 수를 줄인 버전 |
| `Fmultiplier.v` | `Fmultiplier` | 부호는 XOR, 지수는 두 지수의 합에서 bias(127)를 빼서 구한다. 숨은 비트를 붙인 24×24비트 가수 곱을 정규화하고 반올림한다. 입력이 0이면 0을 내고, 예외 입력은 `exception` 출력으로 알린다. |
| `Fdivider.v` | `Fdivider` | Newton–Raphson으로 1/B를 구한 뒤 A×(1/B)를 계산한다. B의 가수를 [0.5, 1) 범위의 D로 옮겨 1차식 초기값을 잡고 x ← x(2 − D·x)를 세 번 반복한다. 내부는 위의 곱셈기와 뺄셈기 인스턴스로만 이루어지며, 결과가 나올 때까지 A와 B를 유지해야 한다. |

덧셈기 세 파일은 모듈 이름이 같으므로 프로젝트에는 하나만 넣는다.

## 검증

- `test_bench/`: 연산기별 테스트벤치(`Fadder_Fsubtractor_tb.v`, `Fmultiplier_tb.v`, `Fdivider_tb.v`). 클록마다 무작위 입력을 넣는다.
- `test_bench/100_test_result/`: 덧셈·뺄셈·곱셈·나눗셈마다 입력 100쌍의 계산값과 시뮬레이션 값을 나란히 적은 엑셀 표.
- `real_to_float/real_to_float.py`: 탭으로 구분한 실수 목록(`example.txt`)을 32비트 이진 문자열로 바꿔 `new_file.csv`로 저장한다. 테스트 입력을 만들 때 썼다.

## 실행

```bash
pip install -r requirements.txt        # bitstring
cd real_to_float && python real_to_float.py
```

시뮬레이션은 Vivado에서 `floating_point_number_calculator/`의 소스와 원하는 테스트벤치를 추가한 뒤 behavioral simulation으로 돌린다.

## 알려진 한계

- 오버플로와 언더플로를 처리하지 않는다(소스 머리말의 NOTE).
- 덧셈기는 정렬 때 밀려난 비트를 버린다(반올림 없음). 곱셈기의 반올림도 IEEE 754의 round to nearest even과 다르다.
- 덧셈기는 두 입력의 비트가 같으면 `IsSub`와 관계없이 0을 낸다(A+A도 0).
- 무한대·NaN 처리는 완전하지 않다. 곱셈기의 NaN 검사는 지수를 `8'hFF`가 아니라 `8'b1`과 비교한다.
- `Fdivider_tb.v`는 지금 `Fmultiplier`를 인스턴스화한다. 나눗셈을 시뮬레이션하려면 `Fdivider`로 바꾼다.

## 신경망 데모

`DNN.v`와 `Neural_Netowrk/`는 위 연산기로 만든 작은 신경망(입력 3, 은닉 3, 출력 1, 시그모이드, 역전파 학습)이다. 주차장의 가격, 거리, 남은 자리를 입력으로 받아 사용자의 평가 점수를 예측한다. 구조를 다듬지 않은 초기 실험이므로 연산기를 엮어 쓴 예로만 참고하면 된다. 테스트벤치는 `test_bench/`의 `DNN_tb.v`, `sigmoid_tb.v`, `sigmoid_deriv_tb.v`, `backprop_step1_tb.v`, `backprop_step2_tb.v`이다.

<details>
<summary>처음 README의 데모 설명</summary>


 현대사회에서 주차공간을 찾을 때 단순하게 네이버 지도 및 구글 지도 등 기존의 어플리케이션을 활용하여 검색만 해도 주차장을 찾을 수 있습니다. 하지만 이런 검색된 주차장들은 보통 사용자의 위치를 기반으로 하여 거리만을 기준으로 나타납니다. 실제로 주차 수요 측정법과 관련된 자료들을 보면, 거리를 제외하고도 단위 면적당 주차발생량, 피크시 주차 집중률, 주차장의 시간당 요금 등 다수의 요인이 주차장의 수요에 복합적인 영향을 끼칩니다. 이러한 점을 고려하여, 사용자가 3가지 요인으로 주차장에 대해 평가한 데이터를 자체적으로 구성한 회로에 학습시킵니다. 학습된 회로는 특정 사용자의 주차장에 대한 평가 점수를 예측합니다.




1. 주차장 선택 시스템 연산 과정
 설계한 시스템은 총 3개의 데이터 항목(가격, 거리, 남은 주차공간)을 각 항목의 기준에 맞게 치환하여 3개의 input으로 생각하고, 이러한 input들에 서로 다른 가중치를 주어 연산하여, 가장 높은 결과값(Output)이 나오는 데이터, 즉 주차장을 추천하는 방식을 따르고 있습니다. 
 각 항목들에 가중치를 주기 위해 input 값에 가중치를 곱하고, 이를 Sigmoid 함수에 넣어 값을 산출하는 뉴런의 기본 구조 방식을 따랐습니다. Sigmoid 함수는 일반적인 Step 함수와 다르게 미분이 가능하고, 여러 데이터들을 폭 넓게 볼 수 있기에 활성화 함수로 채택하기로 결정하였습니다. 또한 모든 신호들이 32비트의 부동소수점에 의거하여 처리될 수 있도록 설계하였습니다. 이를 통해 정규화된 형태로 숫자들을 표현하고 산술 연산을 더욱 간단하게 만들었습니다.

   ![noname01](https://user-images.githubusercontent.com/88180151/215572145-60c56281-e650-4543-b86f-bf2c86bff460.png)

   그림  Forward Propagation 구조도


 이 블록도에서 W1 ~ W12 까지는 가중치를 의미하고, Z1 - Z4은 자신에게 연결된 선들의 합입니다. 예를 들어 Z1의 경우에는 (Input1 * W1 + Input2 * W4 + Input3 * W7)이 되고, Z4의 경우에는 (H1 * W10 + H2 * W11 + H3 * W12)가 됩니다. H1, H2, H3, O1은 Z1 - Z4까지의 값들을 시그모이드 함수에 넣은 값들을 의미합니다.




2 주차장 선택 시스템 학습 과정
 주차장을 선택할 때, 가격, 남은 주차 공간, 거리 등 여러 가지 선택 요소들이 있습니다. 하지만, 개인별로 선호하는 요소들의 차이가 있고, 그러한 선호도의 차이를 적용시키기 위한 시스템입니다.
 설계한 시스템은 Backpropagation의 방식을 사용하고 있습니다. 주차장 선택 시스템에 있는 회로도에 그려진 순서대로 임의의 가중치에 대해 우선적으로 Forward Propagation을 진행합니다. 이후 저희가 설정해놓은 예측값과 Forward Propagation을 통해 얻은 실제값을 비교하여 얻은 오차를 통해 Back propagation을 거쳐 가중치를 업데이트하는 방식을 추구하고 있습니다.

   ![noname02](https://user-images.githubusercontent.com/88180151/215572254-5f28ab59-af8d-401c-bca1-be60ab54810e.png)

   그림  Back Propagation step1
 

 위 그림으로 Back Propagation 1단계를 간단히 설명하자면, 저희가 예측한 값은 o1, 임의의 가중치를 통해 얻은 값은 z4가 되고, 여기서 E(에러)값은 MSE(평균제곱오차)에 의거하여 (o1 - z4)^2 의 형태가 됩니다. 이렇게 구한 E값을 각 임의의 가중치(w10 ~ w12)가 끼치는 영향의 정도를 편미분 근사식을 이용하여 나타낸 후, 그 정도만큼을 해당 가중치에 더해주거나 빼주는 방식을 이용했습니다.  

   ![noname03](https://user-images.githubusercontent.com/88180151/215572314-20e7a0b6-c6cf-4e99-a873-190df93472d9.png)

   그림  Back Propagation step2


 Back propagation 2단계를 설명하자면, 1단계와 마찬가지로 가중치(W1 ~ W9)까지가 E값에 미치는 영향의 정도를 편미분의 근사식을 이용하여 나타낸 후, 그 정도만큼을 해당 가중치에 가감해주는 방식을 이용하고 있습니다. 그림 3을 기준으로 설명을 드리면, 데이터 셋에 있는 Input값 X1, X2, X3에 대해서 임의의 가중치를 곱하여, Z1의 값을 얻고, 이를 Sigmoid 함수에 대입시켜서 H1의 값을 얻습니다. 이후 이렇게 구한 값들을 미리 만들어 놓은 편미분의 근사식에 대입하여, 가중치에 가감시켜야 하는 값을 구했습니다.

</details>
