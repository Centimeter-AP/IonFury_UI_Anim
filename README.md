# 🎮 Ion Fury 모작 — DirectX 9 자체 프레임워크 3D FPS 팀 프로젝트

> DirectX 9 자체 프레임워크로 Ion Fury를 모작한 5인 팀 프로젝트입니다.
> **UI 시스템 전체, 몬스터 · 보스의 방향별 스프라이트 렌더링과 애니메이션, 로딩 · 컷씬 연출**을 담당했습니다.

![인게임 전투](docs/main.gif)

▶️ **[플레이 영상 (YouTube)](https://youtu.be/kCqOtsPS8aQ)**

> ℹ️ 원본 팀 레포: [ryoulim/SR_Team_Project](https://github.com/ryoulim/SR_Team_Project)

<br>

## 📌 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 기간 | 2025.03.10 ~ 2025.04.16 (약 5주) |
| 인원 | 5명 |
| 담당 | **UI 시스템, 몬스터 · 보스 스프라이트 렌더링 · 애니메이션, 로딩 · 컷씬, UI 셰이더** |
| 언어 · 라이브러리 | C++, DirectX 9, HLSL (ps_2_0), ImGui, FMOD |
| 개발 환경 | Visual Studio 2022, GitHub (개인 브랜치 + main 병합) |

<br>

## 🙋 담당 업무 요약

| 분류 | 내용 |
|---|---|
| **UI 매니저** | HUD와 폰트를 한곳에서 관리하는 `UI_Manager` 설계, 레벨별 UI 구성 (일반 · 레이싱 · 보스) |
| **HUD** | 조준점, 초상화(체력 · 상황에 따른 표정 변화), 아머, 탄약, 무기 목록, 보스 HP 바, 레이싱 계기판, 아이템 획득 메시지 |
| **비트맵 폰트** | 글자 이미지를 문자 코드로 찾아 그리는 텍스트 출력, 정렬 · 크기 · 색조 변경 |
| **몬스터 렌더링** | 카메라와 몬스터의 시선 각도로 방향별 스프라이트를 골라 일반 몬스터 8방향 · 보스 16방향 표현, 상태별 애니메이션 연결 |
| **애니메이션** | 일반 몬스터와 보스 구분 없이 몬스터 스프라이트 애니메이션 전반 (상태별 프레임 연결), 헤드샷 판정 |
| **로딩 · 연출** | 스레드 로딩 화면과 로딩 바, 레벨 사이 컷씬, 엔딩 |
| **셰이더** | UI용 픽셀 셰이더 (HP 바 · 로딩 바 마스킹, 색조 변경, 알파 변경 등), 안개 · 번개 이펙트 |

<br>

## 🏗️ 프로젝트 구조

```
SR_Team_Project
├─ Engine/     DirectX 9 프레임워크 (렌더러, 컴포넌트, 레벨 · 오브젝트 관리)
├─ EngineSDK/  클라이언트가 참조하는 엔진 헤더 · 라이브러리
├─ FmodSDK/    사운드
└─ Client/     게임 로직 (플레이어, 몬스터, UI, 레벨, 로더)
   └─ bin/ShaderFiles/  HLSL 셰이더
```

<br>

## ✨ 주요 구현

### 1. 방향별 스프라이트로 그리는 몬스터

| 보스 (16방향) | 일반 몬스터 |
|---|---|
| ![](docs/boss_direction.gif) | ![](docs/monsters.gif) |

*플레이어가 움직이는 방향에 따라 보스의 보이는 면이 바뀝니다.*

**문제**: 원작처럼 몬스터는 3D 모델이 아니라 2D 스프라이트입니다. 항상 카메라를 보는 빌보드로만 그리면, 몬스터가 어느 쪽을 보고 있는지 알 수 없습니다.

**해결**: 몬스터가 보는 방향과 카메라에서 몬스터로 향하는 방향의 각도를 구해, **그 각도에 맞는 방향의 스프라이트**를 고릅니다.

```cpp
void CMonster::Compute_ViewAngle()
{
    // 카메라 위치
    _float4x4 matCamWorld;
    m_pGraphic_Device->GetTransform(D3DTS_VIEW, &matCamWorld);
    matCamWorld.MakeInverseMat(matCamWorld);
    _float3 vCameraPos = { matCamWorld._41, matCamWorld._42, matCamWorld._43 };

    // 몬스터의 시선과, 카메라 → 몬스터 방향 (y 성분 제외)
    _float3 vCurLook  = *m_pTransformCom->Get_State(CTransform::STATE_LOOK) * -1.f;
    _float3 vBillLook = *m_pTransformCom->Get_State(CTransform::STATE_POSITION) - vCameraPos;
    vCurLook.y = vBillLook.y = 0.f;
    D3DXVec3Normalize(&vCurLook, &vCurLook);
    D3DXVec3Normalize(&vBillLook, &vBillLook);

    float cosTheta = max(-1.f, min(1.f, D3DXVec3Dot(&vCurLook, &vBillLook)));
    m_fPlayersViewAngle = D3DXToDegree(acos(cosTheta));

    // 외적의 부호로 왼쪽 / 오른쪽 판단
    float cross = vCurLook.x * vBillLook.z - vCurLook.z * vBillLook.x;
    ...
}
```

- 0° ~ 180° 사이를 일정한 각도로 나눈 스프라이트만 준비합니다. 각도를 나누는 단위(`m_fDivOffset`)는 몬스터마다 정합니다.
  - **일반 몬스터**: 45° 단위, 이미지 5장(정면 · 대각 앞 · 옆 · 대각 뒤 · 뒤)
  - **보스**: 22.5° 단위, 이미지 9장으로 더 부드럽게 회전
- 각도를 단위로 나눠 반올림한 값으로 가장 가까운 방향의 이미지를 고릅니다.
- 반대쪽은 외적의 부호로 판단해, 같은 스프라이트를 **좌우 반전한 빌보드**(`Billboard_Inverse()`)로 그립니다. 그래서 일반 몬스터는 이미지 5장으로 8방향, 보스는 9장으로 16방향을 표현합니다.
- 상태(이동 · 공격 · 피격 · 사망 등)와 방향을 2차원 배열(`m_pTextureMap[state][degree]`)로 묶어, 애니메이션 프레임만 넘기면 되도록 정리했습니다.

📂 [`Monster.cpp` — `Compute_ViewAngle()`, `Set_TextureType()`](Client/private/Monster.cpp) · [`Archangel.cpp`](Client/private/Archangel.cpp) · [`Wenteko.cpp`](Client/private/Wenteko.cpp)

### 2. UI 매니저와 HUD

![HUD](docs/hud.jpg)

*좌하단 초상화 · 체력 · 아머, 우하단 탄약, 화면 중앙 조준점*

| 피격 시 초상화 변화 | 아이템 획득 메시지 | 무기 교체 시 무기 목록 |
|---|---|---|
| ![](docs/portrait.gif) | ![](docs/item_text.gif) | ![](docs/weapon_ui.gif) |

| 레이싱 레벨 UI (속도계 · 보스 HP 바) | 속도계 확대 |
|---|---|
| ![](docs/racing.gif) | ![](docs/speedometer.gif) |

- HUD와 폰트를 싱글톤 `UI_Manager`에서 관리합니다. 플레이어나 레벨은 `Set_Face()`, `Set_RacingSpeed()` 같은 함수만 호출하고, UI 객체를 직접 찾지 않습니다.
- 레벨 종류에 따라 필요한 UI 묶음만 만듭니다 (`Initialize_GamePlayUI()`, `Initialize_RacingUI()`, `Initialize_BossHPUI()`).
- 초상화는 체력 구간과 상황(분노, 웃음 등)에 따라 표정이 바뀝니다. 체력이 줄어들수록 다친 얼굴로 바뀝니다.
- 아이템을 주우면 좌상단에 메시지가 한 줄씩 쌓입니다. 메시지마다 경과 시간을 갖고, 0.3초 동안 나타났다가 2.7초부터 흐려지며 3초 뒤 큐에서 빠집니다.
- 무기를 바꾸면 화면 오른쪽에 가진 무기와 탄약 목록이 잠깐 나타납니다.
- 레이싱 레벨에서는 일반 HUD 대신 속도계 UI를 만들고, 플레이어 속도를 `Set_RacingSpeed()`로 받아 숫자와 게이지에 반영합니다.

📂 [`UI_Manager.cpp`](Client/private/UI_Manager.cpp) · [`Portrait.cpp`](Client/private/Portrait.cpp) · [`ItemDialog.cpp`](Client/private/ItemDialog.cpp) · [`WeaponUI.cpp`](Client/private/WeaponUI.cpp) · [`RacingPanel.cpp`](Client/private/RacingPanel.cpp) · [`BossHPBar.cpp`](Client/private/BossHPBar.cpp)

### 3. 비트맵 폰트

<p align="center"><img src="docs/menu_hover.gif" width="60%"></p>

*메인 메뉴. 마우스를 올린 메뉴의 글자가 밝아집니다.*

- DirectX 9의 글꼴 기능 대신, 원작 느낌의 **글자 이미지**를 써서 텍스트를 그립니다. 문자의 ASCII 코드로 텍스처 번호를 찾고, 글자마다 이미지 너비만큼 옆으로 이동하며 그립니다.
- 왼쪽 · 가운데 정렬, 크기 배율, 색조 변경을 지원해 메뉴, 다이얼로그, 탄약 숫자, 레이싱 속도계에 같은 함수를 씁니다.
- 메뉴 버튼은 마우스 피킹으로 올라간 버튼을 찾고, `Set_ButtonBrightness()`로 해당 글자의 밝기를 올려 강조합니다.

```cpp
for (auto ch : _text)
{
    if (ch != ' ')
    {
        m_fTextureNum = static_cast<_float>(toascii(ch) - 33);   // '!'(33)부터 글자 이미지 순서
        m_pTextureCom->Get_TextureSize(static_cast<_uint>(m_fTextureNum), &m_vSize);
        ...
    }
}
```

📂 [`Font.cpp`](Client/private/Font.cpp) · [`Shader_FontOnly.hlsl`](Client/bin/ShaderFiles/Shader_FontOnly.hlsl)

### 4. UI 셰이더

<p align="center"><img src="docs/boss_hpbar.gif" width="60%"></p>

*보스 HP 바. 남은 체력 비율만큼만 그려지고, 체력이 40% 아래로 떨어지면 색이 바뀝니다.*

UI 이미지를 상황에 맞게 바꾸기 위해 픽셀 셰이더 패스를 만들었습니다.

| 패스 | 용도 |
|---|---|
| `ImageMasking_HPBar` | 체력 비율보다 오른쪽 픽셀을 `discard`해 바를 줄이고, 체력이 낮을수록 색조를 바꿈 |
| `ImageMasking_LoadingBar` | 로딩 진행도만큼 로딩 바를 채움 |
| `ColorChange` · `ShadeChange` | 색조 · 명암 변경 (버튼 강조 등) |
| `AlphaChange` | 투명도 조절 (아이템 획득 메시지가 나타나고 사라지는 효과) |

```hlsl
float4 PS_ImageMasking_HPBar(float2 texCoord : TEXCOORD0) : COLOR
{
    float4 color = tex2D(SamplerTex, texCoord);
    if (texCoord.x >= HPPercent)     // 남은 체력 비율보다 오른쪽은 그리지 않음
        discard;

    float hue = 0;
    if      (HPPercent <= 0.2f && HPPercent > 0.f)  hue = 0.7;
    else if (HPPercent <= 0.4f && HPPercent > 0.2f) hue = 0.8;
    color.rgb = AdjustHue(color.rgb, hue);
    return color;
}
```

📂 [`Shader_TextureEffect.hlsl`](Client/bin/ShaderFiles/Shader_TextureEffect.hlsl)

### 5. 로딩과 컷씬 연출

| 로딩 화면 | 레벨 사이 컷씬 (1.5배속) |
|---|---|
| ![](docs/loading.gif) | ![](docs/cutscene.gif) |

- 다음 레벨의 리소스는 별도 스레드(`_beginthreadex`)에서 불러오고, 그동안 로딩 화면과 로딩 바를 보여 줍니다.
- 레벨이 늘어나면서 로딩 구조를 다시 짰습니다. 이전 레벨과 다음 레벨 정보를 로딩 UI에 넘겨, **어느 레벨에서 어디로 가는지에 따라** 다른 로딩 화면 · 컷씬을 보여 줍니다 (실내 → 실외, 레이싱, 보스, 엔딩 등).

📂 [`Level_Loading.cpp`](Client/private/Level_Loading.cpp) · [`LoadingUI.cpp`](Client/private/LoadingUI.cpp) · [`LoadingCutscene.cpp`](Client/private/LoadingCutscene.cpp)

<br>

## 👥 팀원

| 이름 | 담당 | GitHub |
|---|---|---|
| **박채영** | UI, 몬스터 렌더링 · 애니메이션, 로딩 · 연출, UI 셰이더 | [@Centimeter-AP](https://github.com/Centimeter-AP) |
| **최은성** | 메인 프레임워크 · 플레이어 · 카메라 · 충돌 | [@ryoulim](https://github.com/ryoulim) |
| **신승훈** | 맵 툴 · 상호작용 오브젝트 | [@SeungHun0320](https://github.com/SeungHun0320) |
| **임동하** | 몬스터 · 레이싱보스 · 보스 · 이펙트 | [@Limdongha](https://github.com/Limdongha) |
| **김현석** | 레이싱보스 · 모델링 · 아이템 | [@Kim-hs-rhs](https://github.com/Kim-hs-rhs) |

<br>

> 이 프로젝트는 학습 목적의 모작이며, 원작 Ion Fury의 모든 권리는 원작사에 있습니다.

> 이 README의 정리에는 AI(Claude)의 도움을 받았으며, 담당한 코드는 직접 작성했습니다.

📧 bcy4601@gmail.com
