<div align="center">

# 🎯 Week 10 · DBuffer · Projected Decal

**디퍼드 데칼과 투영 데칼**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![DirectX 11](https://img.shields.io/badge/DirectX_11-107C10?style=for-the-badge&logo=xbox&logoColor=white)
![HLSL](https://img.shields.io/badge/HLSL-5E5E5E?style=for-the-badge)
![ImGui](https://img.shields.io/badge/ImGui-1E1E1E?style=for-the-badge)

*크래프톤 정글 게임테크랩 4기 · 10주차 · 팀 프로젝트*

</div>

---

## 📖 소개

표면에 무늬와 자국을 입히는 데칼 시스템을 만들었습니다. 저는 **DBuffer 데칼 패스, Projected Decal, 데칼 노멀, Fake Spot Light** 등 데칼 전반을 맡았습니다.

## 🙋 내가 맡은 부분

| | 기⁠능 | 내⁠용 |
|:---:|---|---|
| 🎨 | **Decal** | DBuffer 기⁠반 Decal Pass, Normal DBuffer(MRT), Fade, Show Flag · Stat |
| 📽️ | **Projected Decal** | SSD(Screen Space Decal) 전⁠환, 각⁠도 리⁠젝⁠션, 스⁠켈⁠레⁠탈 메⁠시 지⁠원 |
| ✨ | **기⁠타** | Additive Decal, Fake Spot Light, 데⁠칼 프⁠러⁠스⁠텀 컬⁠링, 스⁠트⁠레⁠스 테⁠스⁠트 씬 |

> 📂 **주요 파일:** `DecalRenderer.*`, `DecalSceneProxy.*`, `DecalComponent.*`, `DecalShader.hlsl`

## 🔁 동작 흐름

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD
    A[Depth ·<br/>GBuffer] --> B[데칼 박스<br/>프러스텀 컬링]
    B --> C[깊이로 월드<br/>위치 복원<br/>데칼 공간 투영]
    C --> D[각도 리젝션 ·<br/>Fade]
    D --> E[DBuffer 기록<br/>Color · Normal<br/>MRT]
    E --> F[라이팅<br/>패스에서 합성]
```

## 🚀 빌드 및 실행

```bat
SlnGenerator.bat
```

생성된 `Hitori.slnx`를 Visual Studio 2022로 열고 빌드합니다. (Windows · x64)

## 👥 팀

| 팀⁠원 | 내 커⁠밋 |
|---|:---:|
| chsportfor, minkyole, bigeaglesman | 14개 (merge 제⁠외) |

> 🏷️ 최종 제출본: [v1.0](https://github.com/minkyole/Jungle-week10/releases/tag/v1.0)

---

<div align="center">

[📚 전체 주차 보기 · Jungle-TechLab](https://github.com/minkyole/Jungle-TechLab)

</div>
