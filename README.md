# Awesome Expressive Humanoid Faces

[![DOI](https://img.shields.io/badge/DOI-10.1145%2F3856804-blue)](https://doi.org/10.1145/3856804) [![ACM Computing Surveys](https://img.shields.io/badge/ACM-Computing%20Surveys%202026-red)](https://dl.acm.org/doi/10.1145/3856804) [![Topic page](https://img.shields.io/badge/topic-page-blue)](https://codezx6.github.io/topics/humanoid-facial-expression.html) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of papers on **facial expression and behavior modeling for digital avatars and expressive humanoid robots**: parametric, generative and neural face models (3DMM, blendshapes, FLAME, GANs, diffusion, NeRF, 3D Gaussian splatting), expression retargeting and control (FACS action units, AU-to-actuator mapping, motion capture, reinforcement and imitation learning, LLM-driven expression), deployment on robot faces (Ameca, Sophia, EMYS, Eva, Emo, Nikola, Alter3, Furhat, NAO), and datasets, metrics and benchmarks (AffectNet, RAF-DB, BP4D, DISFA, X2C, ExFace).

The list follows the structure of the survey **[Facial Expression and Behavior Modeling from Digital Avatars to Expressive Humanoid Robots: A Review](https://doi.org/10.1145/3856804)** (ACM Computing Surveys, 2026). Paper links were matched by title and author against Crossref and arXiv.

If this list helps your research, please cite the survey:

```bibtex
@article{zhang2026expressive,
  title   = {Facial Expression and Behavior Modeling from Digital Avatars to Expressive Humanoid Robots: A Review},
  author  = {Zhang, Xu and Cao, Longbing},
  journal = {ACM Computing Surveys},
  year    = {2026},
  doi     = {10.1145/3856804}
}
```

## Taxonomy

- **Modeling paradigms**: parametric (3DMMs, blendshapes) · generative (GANs, diffusion) · volumetric and neural implicit (NeRF, 3DGS, SDF)
- **Expression control**: direct mapping and retargeting · abstract generation from emotion labels, text or audio · learning-based optimization and adaptation
- **Deployment**: parameter-to-actuator mapping and DoF adaptation · real-time onboard computation · calibration and mechanical realism · evaluation on hardware
- **Evaluation**: datasets · metrics (geometry and kinematic, semantic and affective, temporal and runtime) · benchmarks (recognition, synthesis, retargeting, robot-centered)

## Contents

- [Background and motivation](#background-and-motivation)
- [Modeling paradigms](#modeling-paradigms)
- [Expression control strategies](#expression-control-strategies)
- [Deployment to robotic hardware](#deployment-to-robotic-hardware)
- [Evaluation: datasets, metrics and benchmarks](#evaluation-datasets-metrics-and-benchmarks)
- [Future directions](#future-directions)

## Background and motivation

- **Humanoid Robots and Humanoid AI: Review, Perspectives and Directions**. Cao (ACM Computing Surveys, 2026) [[paper]](https://doi.org/10.1145/3770574)
- **AI4Tech: X-AI enabling X-Tech with human-like, generative, decentralized, humanoid and metaverse AI**. Cao (International Journal of Data Science and Analytics, 2024) [[paper]](https://doi.org/10.1007/s41060-024-00615-9)
- **Facial Expression Modeling and Synthesis for Patient Simulator Systems: Past, Present, and Future**. Pourebadi et al. (ACM Transactions on Computing for Healthcare, 2022) [[paper]](https://doi.org/10.1145/3483598)
- **Human-robot facial coexpression**. Hu et al. (Science Robotics, 2024) [[paper]](https://doi.org/10.1126/scirobotics.adi4724)
- **Service robots rising: How humanoid robots influence service experiences and elicit compensatory consumer responses**. Mende et al. (Journal of Marketing Research, 2019) [[paper]](https://doi.org/10.1177/0022243718822827)
- **Learning a model of facial shape and expression from 4D scans**. Li et al. (ACM Transactions on Graphics, 2017) [[paper]](https://doi.org/10.1145/3130800.3130813)
- **Xpress: A system for dynamic, context-aware robot facial expressions using language models**. Antony et al. (Proceedings of the 20th ACM/IEEE International Conference on Human-Robot Interaction, 2025) [[paper]](https://doi.org/10.1109/hri61500.2025.10974045)
- **HAPI: A Model for Learning Robot Facial Expressions from Human Preferences**. Yang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11247632)
- **Social Robots Market: Global Industry Analysis and Forecast (2024–2030)**. Research (Maximize Market Research, 2024) [[search]](https://scholar.google.com/scholar?q=Social%20Robots%20Market%3A%20Global%20Industry%20Analysis%20and%20Forecast%20%282024%E2%80%932030%29)
- **2025 Research Report: Emotion AI Market Set for Significant Growth, Expected to Surpass USD 19 Billion by 2034**. Research et al. (Research and Markets, 2025) [[search]](https://scholar.google.com/scholar?q=2025%20Research%20Report%3A%20Emotion%20AI%20Market%20Set%20for%20Significant%20Growth%2C%20Expected%20to%20Surpass%20USD%2019%20Billion%20by%202034)
- **Imitator: Personalized speech-driven 3D facial animation**. Thambiraja et al. (Proceedings of the IEEE/CVF International Conference on Computer Vision, 2023) [[paper]](https://doi.org/10.1109/iccv51070.2023.01885)
- **A 3D Morphable Model Learnt From 10,000 Faces**. Booth et al. (Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, 2016) [[paper]](https://doi.org/10.1109/cvpr.2016.598)
- **Learning an animatable detailed 3D face model from in-the-wild images**. Feng et al. (ACM Transactions on Graphics, 2021) [[paper]](https://doi.org/10.1145/3450626.3459936)
- **Driving Animatronic Robot Facial Expression From Speech**. Li et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2024) [[paper]](https://doi.org/10.1109/iros58592.2024.10801970)
- **Diffused heads: Diffusion models beat GANs on talking-face generation**. Stypułkowski et al. (Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision, 2024) [[paper]](https://doi.org/10.1109/wacv57701.2024.00502)
- **FaceVerse: a fine-grained and detail-controllable 3D face morphable model from a hybrid dataset**. Wang et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022) [[paper]](https://doi.org/10.1109/cvpr52688.2022.01969)
- **Face2Face: Real-time face capture and reenactment of RGB videos**. Thies et al. (Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, 2016) [[paper]](https://arxiv.org/abs/2007.14808)
- **Gaussian head avatar: Ultra high-fidelity head avatar via dynamic Gaussians**. Xu et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2024) [[paper]](https://doi.org/10.1109/cvpr52733.2024.00189)
- **DALL-E-Bot: Introducing web-scale diffusion models to robotics**. Kapelyukh et al. (IEEE Robotics and Automation Letters, 2023) [[paper]](https://doi.org/10.1109/lra.2023.3272516)
- **AvatARoid: A Motion-Mapped AR Overlay to Bridge the Embodiment Gap Between Robots and Teleoperators in Robot-Mediated Telepresence**. Ghimire et al. (Proceedings of the 2025 CHI Conference on Human Factors in Computing Systems, 2025) [[paper]](https://doi.org/10.1145/3706598.3713812)
- **In-depth behavior understanding and use: The behavior informatics approach**. Cao (Information Sciences, 2010) [[paper]](https://doi.org/10.1016/j.ins.2010.03.025)
- **Smile like you mean it: Driving animatronic robotic face with learned models**. Chen et al. (Proceedings of the IEEE International Conference on Robotics and Automation, 2021) [[paper]](https://doi.org/10.1109/icra48506.2021.9560797)
- **3D morphable face models–-past, present, and future**. Egger et al. (ACM Transactions on Graphics, 2020) [[paper]](https://doi.org/10.1145/3395208)

## Modeling paradigms

- **Learning an animatable detailed 3D face model from in-the-wild images**. Feng et al. (ACM Transactions on Graphics, 2021) [[paper]](https://doi.org/10.1145/3450626.3459936)
- **A style-based generator architecture for generative adversarial networks**. Karras et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2019) [[paper]](https://arxiv.org/abs/1812.04948)
- **Denoising diffusion probabilistic models**. Ho et al. (Advances in Neural Information Processing Systems, 2020) [[paper]](https://arxiv.org/abs/2006.11239)
- **NeRF: Representing scenes as neural radiance fields for view synthesis**. Mildenhall et al. (Communications of the ACM, 2022) [[paper]](https://arxiv.org/abs/2003.08934)
- **3D Gaussian splatting for real-time radiance field rendering**. Kerbl et al. (ACM Transactions on Graphics, 2023) [[paper]](https://doi.org/10.1145/3592433)

### Constraints between Robotic Hardware and Modeling Paradigms

- **Furhat: a back-projected human-like robot head for multiparty human-machine interaction**. Al Moubayed et al. (Cognitive Behavioural Systems: COST 2102 International Training School, Dresden, Germany, February 21–26, 2011, Revised Selected Papers, 2012) [[paper]](https://doi.org/10.1007/978-3-642-34584-5_9)
- **Exercising with Baxter: preliminary support for assistive social-physical human-robot interaction**. Fitter et al. (Journal of NeuroEngineering and Rehabilitation, 2020) [[paper]](https://doi.org/10.1186/s12984-020-0642-5)
- **Real-Time Imitation of Human Head Motions, Blinks and Emotions by Nao Robot: A Closed-Loop Approach**. Rayati et al. (Proceedings of the 11th RSI International Conference on Robotics and Mechatronics, 2023) [[paper]](https://doi.org/10.1109/icrom60803.2023.10412471)
- **A Comprehensive Review of Humanoid Robots**. Sheng et al. (SmartBot, 2025) [[search]](https://scholar.google.com/scholar?q=A%20Comprehensive%20Review%20of%20Humanoid%20Robots)
- **EMYS–-emotive head of a social robot**. Kędzierski et al. (International Journal of Social Robotics, 2013) [[paper]](https://doi.org/10.1007/s12369-013-0183-1)
- **An evaluation study of robot designs for smart environments**. Bernotat et al. (Proceedings of the Companion of the 2017 ACM/IEEE International Conference on Human-Robot Interaction, 2017) [[paper]](https://doi.org/10.1145/3029798.3038429)
- **Smile like you mean it: Driving animatronic robotic face with learned models**. Chen et al. (Proceedings of the IEEE International Conference on Robotics and Automation, 2021) [[paper]](https://doi.org/10.1109/icra48506.2021.9560797)
- **X2C: A Large-Scale Benchmark for Nuanced Humanoid Facial Expression Imitation**. Li et al. (Pattern Recognition, 2027) [[paper]](https://doi.org/10.1016/j.patcog.2026.114669)
- **Learning to Make Facial Expressions**. Wu et al. (Proceedings of the IEEE 8th International Conference on Development and Learning, 2009) [[paper]](https://doi.org/10.1109/devlrn.2009.5175536)
- **Human-robot facial coexpression**. Hu et al. (Science Robotics, 2024) [[paper]](https://doi.org/10.1126/scirobotics.adi4724)
- **HAPI: A Model for Learning Robot Facial Expressions from Human Preferences**. Yang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11247632)
- **How the social robot Sophia is mediated by a YouTube video**. Fortunati et al. (New Media & Society, 2024) [[search]](https://scholar.google.com/scholar?q=How%20the%20social%20robot%20Sophia%20is%20mediated%20by%20a%20YouTube%20video)
- **Can a humanoid robot be part of the organizational workforce? a user study leveraging sentiment analysis**. Mishra et al. (Proceedings of the 28th IEEE International Conference on Robot and Human Interactive Communication, 2019) [[paper]](https://doi.org/10.1109/ro-man46459.2019.8956349)
- **ExFace: Expressive Facial Control for Humanoid Robots with Diffusion Transformers and Bootstrap Training**. Zhang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11245965)

### Parametric Modeling Paradigm

- **A morphable model for the synthesis of 3D faces**. Blanz et al. (Proceedings of the 26th Annual Conference on Computer Graphics and Interactive Techniques, 1999) [[paper]](https://doi.org/10.1145/311535.311556)
- **Learning a model of facial shape and expression from 4D scans**. Li et al. (ACM Transactions on Graphics, 2017) [[paper]](https://doi.org/10.1145/3130800.3130813)
- **Learning controls for blend shape based realistic facial animation**. Joshi et al. (Proceedings of the 2003 ACM SIGGRAPH/Eurographics Symposium on Computer Animation, 2003) [[paper]](https://doi.org/10.1145/965400.965571)
- **Facing the FACS–-using AI to evaluate and control facial action units in humanoid robot face development**. Auflem et al. (Frontiers in Robotics and AI, 2022) [[paper]](https://doi.org/10.3389/frobt.2022.887645)
- **Generation of realistic robot facial expressions for human robot interaction**. Park et al. (Journal of Intelligent & Robotic Systems, 2015) [[paper]](https://doi.org/10.1007/s10846-014-0066-1)
- **Cross-domain and disentangled face manipulation with 3D guidance**. Wang et al. (IEEE Transactions on Visualization and Computer Graphics, 2023) [[paper]](https://doi.org/10.1109/tvcg.2021.3139913)
- **Beyond 3DMM: Learning to capture high-fidelity 3D face shape**. Zhu et al. (IEEE Transactions on Pattern Analysis and Machine Intelligence, 2023) [[paper]](https://doi.org/10.1109/tpami.2022.3164131)
- **i3DMM: Deep implicit 3D morphable model of human heads**. Yenamandra et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2021) [[paper]](https://doi.org/10.1109/cvpr46437.2021.01261)
- **Morphable face models - an open framework**. Gerig et al. (Proceedings of the 13th IEEE International Conference on Automatic Face & Gesture Recognition, 2018) [[paper]](https://doi.org/10.1109/fg.2018.00021)
- **A 3D Morphable Model Learnt From 10,000 Faces**. Booth et al. (Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, 2016) [[paper]](https://doi.org/10.1109/cvpr.2016.598)
- **ImFace++: A sophisticated nonlinear 3D morphable face model with implicit neural representations**. Zheng et al. (IEEE Transactions on Pattern Analysis and Machine Intelligence, 2025) [[paper]](https://doi.org/10.1109/tpami.2024.3480151)
- **EMOCA: Emotion Driven Monocular Face Capture and Animation**. Daně et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022) [[paper]](https://doi.org/10.1109/cvpr52688.2022.01967)
- **Learning an animatable detailed 3D face model from in-the-wild images**. Feng et al. (ACM Transactions on Graphics, 2021) [[paper]](https://doi.org/10.1145/3450626.3459936)
- **Direct manipulation blendshapes**. Lewis et al. (IEEE Computer Graphics and Applications, 2010) [[paper]](https://doi.org/10.1109/mcg.2010.41)
- **Driving Animatronic Robot Facial Expression From Speech**. Li et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2024) [[paper]](https://doi.org/10.1109/iros58592.2024.10801970)
- **ExGenNet: Learning to generate robotic facial expression using facial expression recognition**. Rawal et al. (Frontiers in Robotics and AI, 2022) [[paper]](https://doi.org/10.3389/frobt.2021.730317)
- **Learning to Control an Android Robot Head for Facial Animation**. Heisler et al. (Companion of the 2024 ACM/IEEE International Conference on Human-Robot Interaction, 2024) [[paper]](https://doi.org/10.1145/3610978.3640674)
- **Humanoid robot heads for human-robot interaction: A review**. Li et al. (Science China Technological Sciences, 2024) [[paper]](https://doi.org/10.1007/s11431-023-2493-y)

### Generative Modeling Paradigm

- **Driving Animatronic Robot Facial Expression From Speech**. Li et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2024) [[paper]](https://doi.org/10.1109/iros58592.2024.10801970)
- **ExFace: Expressive Facial Control for Humanoid Robots with Diffusion Transformers and Bootstrap Training**. Zhang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11245965)
- **A style-based generator architecture for generative adversarial networks**. Karras et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2019) [[paper]](https://arxiv.org/abs/1812.04948)
- **StyleAU: StyleGAN based Facial Action Unit Manipulation for Expression Editing**. Guo et al. (Proceedings of the IEEE International Joint Conference on Biometrics, 2023) [[paper]](https://doi.org/10.1109/ijcb57857.2023.10448612)
- **Unlocking Human-Like Facial Expressions in Humanoid Robots: A Novel Approach for Action Unit Driven Facial Expression Disentangled Synthesis**. Liu et al. (IEEE Transactions on Robotics, 2024) [[paper]](https://doi.org/10.1109/tro.2024.3422051)
- **Exp-GAN: 3D-aware facial image generation with expression control**. Lee et al. (Proceedings of the Asian Conference on Computer Vision, 2022) [[paper]](https://doi.org/10.1007/978-3-031-26293-7_10)
- **Cross-domain and disentangled face manipulation with 3D guidance**. Wang et al. (IEEE Transactions on Visualization and Computer Graphics, 2023) [[paper]](https://doi.org/10.1109/tvcg.2021.3139913)
- **ExGenNet: Learning to generate robotic facial expression using facial expression recognition**. Rawal et al. (Frontiers in Robotics and AI, 2022) [[paper]](https://doi.org/10.3389/frobt.2021.730317)
- **Denoising diffusion probabilistic models**. Ho et al. (Advances in Neural Information Processing Systems, 2020) [[paper]](https://arxiv.org/abs/2006.11239)
- **High-resolution image synthesis with latent diffusion models**. Rombach et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022) [[paper]](https://doi.org/10.1109/cvpr52688.2022.01042)
- **Animate anyone: Consistent and controllable image-to-video synthesis for character animation**. Hu (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2024) [[paper]](https://doi.org/10.1109/cvpr52733.2024.00779)
- **DiffusionRig: Learning personalized priors for facial appearance editing**. Ding et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023) [[paper]](https://doi.org/10.1109/cvpr52729.2023.01225)
- **Face animation with an attribute-guided diffusion model**. Zeng et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023) [[paper]](https://doi.org/10.1109/cvprw59228.2023.00070)
- **SkyReels-A1: Expressive portrait animation in video diffusion transformers**. Qiu et al. (arXiv preprint arXiv:2502.10841, 2025) [[paper]](https://arxiv.org/abs/2502.10841)
- **Diffusion policy: Visuomotor policy learning via action diffusion**. Chi et al. (The International Journal of Robotics Research, 2025) [[paper]](https://doi.org/10.1177/02783649241273668)

### Volumetric and Neural Implicit Models

- **NeRF: Representing scenes as neural radiance fields for view synthesis**. Mildenhall et al. (Communications of the ACM, 2022) [[paper]](https://arxiv.org/abs/2003.08934)
- **Dynamic neural radiance fields for monocular 4D facial avatar reconstruction**. Gafni et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2021) [[paper]](https://doi.org/10.1109/cvpr46437.2021.00854)
- **DeepSDF: Learning continuous signed distance functions for shape representation**. Park et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2019) [[paper]](https://doi.org/10.1109/cvpr.2019.00025)
- **3D Gaussian splatting in robotics: A survey**. Zhu et al. (arXiv preprint arXiv:2410.12262, 2024) [[paper]](https://arxiv.org/abs/2410.12262)
- **HeadNeRF: A real-time NeRF-based parametric head model**. Hong et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022) [[paper]](https://doi.org/10.1109/cvpr52688.2022.01973)
- **CoNFies: Controllable neural face avatars**. Yu et al. (Proceedings of the 17th IEEE International Conference on Automatic Face and Gesture Recognition, 2023) [[paper]](https://doi.org/10.1109/fg57933.2023.10042763)
- **LC-NeRF: Local controllable face generation in neural radiance field**. Zhou et al. (IEEE Transactions on Visualization and Computer Graphics, 2024) [[paper]](https://doi.org/10.1109/tvcg.2023.3293653)
- **VolTeMorph: Real-time, Controllable and Generalizable Animation of Volumetric Representations**. Garbin et al. (Computer Graphics Forum, 2024) [[paper]](https://doi.org/10.1111/cgf.15117)
- **RigNeRF: Fully controllable neural 3D portraits**. Athar et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022) [[paper]](https://doi.org/10.1109/cvpr52688.2022.01972)
- **3D Gaussian splatting for real-time radiance field rendering**. Kerbl et al. (ACM Transactions on Graphics, 2023) [[paper]](https://doi.org/10.1145/3592433)
- **HeadStudio: Text to Animatable Head Avatars with 3D Gaussian Splatting**. Zhou et al. (Proceedings of the European Conference on Computer Vision, 2024) [[paper]](https://doi.org/10.1007/978-3-031-73411-3_9)
- **GaussianAvatars: Photorealistic Head Avatars with Rigged 3D Gaussians**. Qian et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2024) [[paper]](https://doi.org/10.1109/cvpr52733.2024.01919)
- **InstantAvatar: Learning avatars from monocular video in 60 seconds**. Jiang et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023) [[paper]](https://doi.org/10.1109/cvpr52729.2023.01623)
- **HeadSculpt: Crafting 3D head avatars with text**. Han et al. (Advances in Neural Information Processing Systems, 2023) [[paper]](https://arxiv.org/abs/2306.03038)
- **GaussianEditor: Editing 3D Gaussians delicately with text instructions**. Wang et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2024) [[paper]](https://arxiv.org/abs/2311.16037)
- **Deformable 3D Gaussians for high-fidelity monocular dynamic scene reconstruction**. Yang et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2024) [[paper]](https://doi.org/10.1109/cvpr52733.2024.01922)
- **Occupancy networks: Learning 3D reconstruction in function space**. Mescheder et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2019) [[paper]](https://doi.org/10.1109/cvpr.2019.00459)
- **Learning a model of facial shape and expression from 4D scans**. Li et al. (ACM Transactions on Graphics, 2017) [[paper]](https://doi.org/10.1145/3130800.3130813)
- **A morphable model for the synthesis of 3D faces**. Blanz et al. (Proceedings of the 26th Annual Conference on Computer Graphics and Interactive Techniques, 1999) [[paper]](https://doi.org/10.1145/311535.311556)
- **Learning an animatable detailed 3D face model from in-the-wild images**. Feng et al. (ACM Transactions on Graphics, 2021) [[paper]](https://doi.org/10.1145/3450626.3459936)
- **Learning controls for blend shape based realistic facial animation**. Joshi et al. (Proceedings of the 2003 ACM SIGGRAPH/Eurographics Symposium on Computer Animation, 2003) [[paper]](https://doi.org/10.1145/965400.965571)
- **Humanoid robot heads for human-robot interaction: A review**. Li et al. (Science China Technological Sciences, 2024) [[paper]](https://doi.org/10.1007/s11431-023-2493-y)
- **The implementation and evaluation of individual preference in robot facial expression based on emotion estimation using biological signals**. Sripian et al. (Sensors, 2021) [[paper]](https://doi.org/10.3390/s21186322)
- **A style-based generator architecture for generative adversarial networks**. Karras et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2019) [[paper]](https://arxiv.org/abs/1812.04948)
- **Diffused heads: Diffusion models beat GANs on talking-face generation**. Stypułkowski et al. (Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision, 2024) [[paper]](https://doi.org/10.1109/wacv57701.2024.00502)
- **Animate anyone: Consistent and controllable image-to-video synthesis for character animation**. Hu (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2024) [[paper]](https://doi.org/10.1109/cvpr52733.2024.00779)
- **High-resolution image synthesis with latent diffusion models**. Rombach et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022) [[paper]](https://doi.org/10.1109/cvpr52688.2022.01042)
- **SynFER: Towards Boosting Facial Expression Recognition with Synthetic Data**. He et al. (Proceedings of the IEEE/CVF International Conference on Computer Vision, 2025) [[paper]](https://doi.org/10.1109/iccv51701.2025.00949)
- **HISR: Hybrid implicit surface representation for photorealistic 3D human reconstruction**. Wang et al. (Proceedings of the AAAI Conference on Artificial Intelligence, 2024) [[paper]](https://doi.org/10.1609/aaai.v38i6.28337)
- **TranSplat: Generalizable 3D Gaussian splatting from sparse multi-view images with transformers**. Zhang et al. (Proceedings of the AAAI Conference on Artificial Intelligence, 2025) [[paper]](https://doi.org/10.1609/aaai.v39i9.33070)
- **ExFace: Expressive Facial Control for Humanoid Robots with Diffusion Transformers and Bootstrap Training**. Zhang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11245965)
- **DiffusionRig: Learning personalized priors for facial appearance editing**. Ding et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023) [[paper]](https://doi.org/10.1109/cvpr52729.2023.01225)
- **EMOCA: Emotion Driven Monocular Face Capture and Animation**. Daně et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022) [[paper]](https://doi.org/10.1109/cvpr52688.2022.01967)
- **Exp-GAN: 3D-aware facial image generation with expression control**. Lee et al. (Proceedings of the Asian Conference on Computer Vision, 2022) [[paper]](https://doi.org/10.1007/978-3-031-26293-7_10)
- **L2M-GAN: Learning to manipulate latent space semantics for facial attribute editing**. Yang et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2021) [[paper]](https://doi.org/10.1109/cvpr46437.2021.00297)
- **StyleAU: StyleGAN based Facial Action Unit Manipulation for Expression Editing**. Guo et al. (Proceedings of the IEEE International Joint Conference on Biometrics, 2023) [[paper]](https://doi.org/10.1109/ijcb57857.2023.10448612)
- **SkyReels-A1: Expressive portrait animation in video diffusion transformers**. Qiu et al. (arXiv preprint arXiv:2502.10841, 2025) [[paper]](https://arxiv.org/abs/2502.10841)
- **ExGenNet: Learning to generate robotic facial expression using facial expression recognition**. Rawal et al. (Frontiers in Robotics and AI, 2022) [[paper]](https://doi.org/10.3389/frobt.2021.730317)
- **HAPI: A Model for Learning Robot Facial Expressions from Human Preferences**. Yang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11247632)
- **Smile like you mean it: Driving animatronic robotic face with learned models**. Chen et al. (Proceedings of the IEEE International Conference on Robotics and Automation, 2021) [[paper]](https://doi.org/10.1109/icra48506.2021.9560797)
- **Face animation with an attribute-guided diffusion model**. Zeng et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023) [[paper]](https://doi.org/10.1109/cvprw59228.2023.00070)
- **Cross-domain and disentangled face manipulation with 3D guidance**. Wang et al. (IEEE Transactions on Visualization and Computer Graphics, 2023) [[paper]](https://doi.org/10.1109/tvcg.2021.3139913)
- **3D-aware face editing via warping-guided latent direction learning**. Cheng et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2024) [[paper]](https://doi.org/10.1109/cvpr52733.2024.00093)
- **GIRAFFE: Representing scenes as compositional generative neural feature fields**. Niemeyer et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2021) [[paper]](https://doi.org/10.1109/cvpr46437.2021.01129)
- **Direct3D: Scalable image-to-3D generation via 3D latent diffusion transformer**. Wu et al. (Advances in Neural Information Processing Systems, 2024) [[paper]](https://doi.org/10.52202/079017-3873)
- **GaussianCube: A structured and explicit radiance representation for 3D generative modeling**. Zhang et al. (Advances in Neural Information Processing Systems, 2024) [[paper]](https://doi.org/10.52202/079017-3091)
- **GaussianEditor: Swift and controllable 3D editing with Gaussian splatting**. Chen et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2024) [[paper]](https://doi.org/10.1109/cvpr52733.2024.02029)
- **I M Avatar: Implicit morphable head avatars from videos**. Zheng et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022) [[paper]](https://doi.org/10.1109/cvpr52688.2022.01318)
- **Neural deformation graphs for globally-consistent non-rigid reconstruction**. Bozic et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2021) [[paper]](https://doi.org/10.1109/cvpr46437.2021.00150)
- **Implicit neural representation for physics-driven actuated soft bodies**. Yang et al. (ACM Transactions on Graphics, 2022) [[paper]](https://doi.org/10.1145/3528223.3530156)
- **i3DMM: Deep implicit 3D morphable model of human heads**. Yenamandra et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2021) [[paper]](https://doi.org/10.1109/cvpr46437.2021.01261)
- **CoLa-SDF: Controllable Latent StyleSDF for Disentangled 3D Face Generation**. Dey et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops, 2024) [[paper]](https://doi.org/10.1109/cvprw63382.2024.00291)
- **DiffusionAvatars: Deferred diffusion for high-fidelity 3D head avatars**. Kirschstein et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2024) [[paper]](https://doi.org/10.1109/cvpr52733.2024.00524)
- **FaceDNeRF: semantics-driven face reconstruction, prompt editing and relighting with diffusion models**. Zhang et al. (Advances in Neural Information Processing Systems, 2023) [[paper]](https://doi.org/10.52202/075280-2428)
- **Arc2Avatar: Generating Expressive 3D Avatars from a Single Image via ID Guidance**. Gerogiannis et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2025) [[paper]](https://doi.org/10.1109/cvpr52734.2025.01006)

## Expression control strategies

- **Facial emotion expressions in human–robot interaction: A survey**. Rawal et al. (International Journal of Social Robotics, 2022) [[paper]](https://doi.org/10.1007/s12369-022-00867-0)
- **Emotion and sociable humanoid robots**. Breazeal (International Journal of Human-Computer Studies, 2003) [[paper]](https://doi.org/10.1016/s1071-5819(03)00018-1)
- **Human–robot interaction: a survey**. Goodrich et al. (Foundations and Trends in Human-Computer Interaction, 2008) [[paper]](https://doi.org/10.1561/9781601980939)
- **Facial feedback for reinforcement learning: a case study and offline analysis using the TAMER framework**. Li et al. (Autonomous Agents and Multi-Agent Systems, 2020) [[paper]](https://doi.org/10.1007/s10458-020-09447-w)
- **Learning to Make Facial Expressions**. Wu et al. (Proceedings of the IEEE 8th International Conference on Development and Learning, 2009) [[paper]](https://doi.org/10.1109/devlrn.2009.5175536)

### Direct Mapping and Retargeting

- **Smile like you mean it: Driving animatronic robotic face with learned models**. Chen et al. (Proceedings of the IEEE International Conference on Robotics and Automation, 2021) [[paper]](https://doi.org/10.1109/icra48506.2021.9560797)
- **Face2Face: Real-time face capture and reenactment of RGB videos**. Thies et al. (Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, 2016) [[paper]](https://arxiv.org/abs/2007.14808)
- **ExFace: Expressive Facial Control for Humanoid Robots with Diffusion Transformers and Bootstrap Training**. Zhang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11245965)
- **OpenFace: an open source facial behavior analysis toolkit**. Baltrušaitis et al. (Proceedings of the IEEE Winter Conference on Applications of Computer Vision, 2016) [[paper]](https://doi.org/10.1109/wacv.2016.7477553)
- **MediaPipe: A framework for building perception pipelines**. Lugaresi et al. (arXiv preprint arXiv:1906.08172, 2019) [[paper]](https://arxiv.org/abs/1906.08172)
- **Facial emotion expressions in human–robot interaction: A survey**. Rawal et al. (International Journal of Social Robotics, 2022) [[paper]](https://doi.org/10.1007/s12369-022-00867-0)
- **Real-Time Imitation of Human Head Motions, Blinks and Emotions by Nao Robot: A Closed-Loop Approach**. Rayati et al. (Proceedings of the 11th RSI International Conference on Robotics and Mechatronics, 2023) [[paper]](https://doi.org/10.1109/icrom60803.2023.10412471)
- **Generalized Procrustes analysis**. Gower (Psychometrika, 1975) [[paper]](https://doi.org/10.1007/bf02291478)
- **3D morphable face models–-past, present, and future**. Egger et al. (ACM Transactions on Graphics, 2020) [[paper]](https://doi.org/10.1145/3395208)
- **Learning an animatable detailed 3D face model from in-the-wild images**. Feng et al. (ACM Transactions on Graphics, 2021) [[paper]](https://doi.org/10.1145/3450626.3459936)
- **Context-Sensitive Affect Recognition for a Robotic Game Companion**. Castellano et al. (ACM Transactions on Interactive Intelligent Systems, 2014) [[paper]](https://doi.org/10.1145/2622615)
- **Emotion recognition from unimodal to multimodal analysis: A review**. Ezzameli et al. (Information Fusion, 2023) [[paper]](https://doi.org/10.1016/j.inffus.2023.101847)
- **Reconstructing detailed dynamic face geometry from monocular video**. Garrido et al. (ACM Transactions on Graphics, 2013) [[paper]](https://doi.org/10.1145/2508363.2508380)
- **Direct manipulation blendshapes**. Lewis et al. (IEEE Computer Graphics and Applications, 2010) [[paper]](https://doi.org/10.1109/mcg.2010.41)
- **FaceVerse: a fine-grained and detail-controllable 3D face morphable model from a hybrid dataset**. Wang et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022) [[paper]](https://doi.org/10.1109/cvpr52688.2022.01969)
- **ImitationNet: Unsupervised Human-to-Robot Motion Retargeting via Shared Latent Space**. Yan et al. (Proceedings of the 22nd IEEE-RAS International Conference on Humanoid Robots, 2023) [[paper]](https://doi.org/10.1109/humanoids57100.2023.10375150)
- **Synthesizing animations of human manipulation tasks**. Yamane et al. (ACM SIGGRAPH 2004 Papers, 2004) [[paper]](https://doi.org/10.1145/1186562.1015756)
- **A Two-Stage Facial Kinematic Control Strategy for Humanoid Robots Based on Keyframe Detection and Keypoint Cubic Spline Interpolation**. Yuan et al. (Mathematics, 2024) [[paper]](https://doi.org/10.3390/math12203278)
- **Learning and generalization of motor skills by learning from demonstration**. Pastor et al. (Proceedings of the IEEE International Conference on Robotics and Automation, 2009) [[paper]](https://doi.org/10.1109/robot.2009.5152385)
- **Body Shape-Guided Motion Retargeting to Reduce Effort on Human to Humanoid Landmark Placements**. Lim et al. (IEEE Access, 2021) [[paper]](https://doi.org/10.1109/access.2021.3065140)
- **Driving Animatronic Robot Facial Expression From Speech**. Li et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2024) [[paper]](https://doi.org/10.1109/iros58592.2024.10801970)
- **Facial expression imitation in human robot interaction**. Ge et al. (Proceedings of the 17th IEEE International Symposium on Robot and Human Interactive Communication, 2008) [[paper]](https://doi.org/10.1109/roman.2008.4600668)

### Abstract Generation and Synthesis

- **Emotion and sociable humanoid robots**. Breazeal (International Journal of Human-Computer Studies, 2003) [[paper]](https://doi.org/10.1016/s1071-5819(03)00018-1)
- **Real-Time Imitation of Human Head Motions, Blinks and Emotions by Nao Robot: A Closed-Loop Approach**. Rayati et al. (Proceedings of the 11th RSI International Conference on Robotics and Mechatronics, 2023) [[paper]](https://doi.org/10.1109/icrom60803.2023.10412471)
- **Xpress: A system for dynamic, context-aware robot facial expressions using language models**. Antony et al. (Proceedings of the 20th ACM/IEEE International Conference on Human-Robot Interaction, 2025) [[paper]](https://doi.org/10.1109/hri61500.2025.10974045)
- **Real-time emotion generation in human-robot dialogue using large language models**. Mishra et al. (Frontiers in Robotics and AI, 2023) [[paper]](https://doi.org/10.3389/frobt.2023.1271610)
- **From text to motion: grounding GPT-4 in a humanoid robot ``Alter3''**. Yoshida et al. (Frontiers in Robotics and AI, 2025) [[paper]](https://doi.org/10.3389/frobt.2025.1581110)
- **LaMI: Large language models for multi-modal human-robot interaction**. Wang et al. (Extended Abstracts of the CHI Conference on Human Factors in Computing Systems, 2024) [[paper]](https://doi.org/10.1145/3613905.3651029)
- **Leveraging Large Language Models in Human-Robot Interaction: A Critical Analysis of Potential and Pitfalls**. Atuhurra (arXiv preprint arXiv:2405.00693, 2024) [[paper]](https://arxiv.org/abs/2405.00693)
- **Facing the FACS–-using AI to evaluate and control facial action units in humanoid robot face development**. Auflem et al. (Frontiers in Robotics and AI, 2022) [[paper]](https://doi.org/10.3389/frobt.2022.887645)
- **Learning to Make Facial Expressions**. Wu et al. (Proceedings of the IEEE 8th International Conference on Development and Learning, 2009) [[paper]](https://doi.org/10.1109/devlrn.2009.5175536)
- **Unlocking Human-Like Facial Expressions in Humanoid Robots: A Novel Approach for Action Unit Driven Facial Expression Disentangled Synthesis**. Liu et al. (IEEE Transactions on Robotics, 2024) [[paper]](https://doi.org/10.1109/tro.2024.3422051)
- **Automatic Generation of Dynamic Arousal Expression Based on Decaying Wave Synthesis for Robot Faces**. Ishihara et al. (Journal of Robotics and Mechatronics, 2024) [[paper]](https://doi.org/10.20965/jrm.2024.p1481)
- **Facial expression realization of humanoid robot head and strain-based anthropomorphic evaluation of robot facial expressions**. Yan et al. (Biomimetics, 2024) [[paper]](https://doi.org/10.3390/biomimetics9030122)
- **The circumplex model of affect: An integrative approach to affective neuroscience, cognitive development, and psychopathology**. Posner et al. (Development and Psychopathology, 2005) [[paper]](https://doi.org/10.1017/s0954579405050340)
- **Emotion and mood blending in embodied artificial agents: Expressing affective states in the mini social robot**. Fernandez-Rodicio et al. (International Journal of Social Robotics, 2022) [[paper]](https://doi.org/10.1007/s12369-022-00915-9)
- **An Artificial Intelligence Model for Sensing Affective Valence and Arousal from Facial Images**. Nomiya et al. (Sensors, 2025) [[paper]](https://doi.org/10.3390/s25041188)
- **Self-report captures 27 distinct categories of emotion bridged by continuous gradients**. Cowen et al. (Proceedings of the National Academy of Sciences, 2017) [[paper]](https://doi.org/10.1073/pnas.1702247114)
- **Social eye gaze in human-robot interaction: a review**. Admoni et al. (Journal of Human-Robot Interaction, 2017) [[paper]](https://doi.org/10.5898/jhri.6.1.admoni)
- **Driving Animatronic Robot Facial Expression From Speech**. Li et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2024) [[paper]](https://doi.org/10.1109/iros58592.2024.10801970)
- **KeyFace: Expressive Audio-Driven Facial Animation for Long Sequences via KeyFrame Interpolation**. Bigata et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2025) [[paper]](https://doi.org/10.1109/cvpr52734.2025.00515)
- **Part-of-speech and prosody-based approaches for robot speech and gesture synchronization**. Perez-Mayos et al. (Journal of Intelligent & Robotic Systems, 2020) [[paper]](https://doi.org/10.1007/s10846-019-01100-3)
- **Diff2Lip: Audio conditioned diffusion models for lip-synchronization**. Mukhopadhyay et al. (Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision, 2024) [[paper]](https://doi.org/10.1109/wacv57701.2024.00521)
- **Emotion rendering for conversational speech synthesis with heterogeneous graph-based context modeling**. Liu et al. (Proceedings of the AAAI Conference on Artificial Intelligence, 2024) [[paper]](https://doi.org/10.1609/aaai.v38i17.29833)
- **Generating robotic speech prosody for human robot interaction: A preliminary study**. Lee (Applied Sciences, 2021) [[paper]](https://doi.org/10.3390/app11083468)

### Learning-Based Optimization and Adaptation

- **Computational human-robot interaction**. Thomaz et al. (Foundations and Trends in Robotics, 2016) [[paper]](https://doi.org/10.1561/9781680832099)
- **ExGenNet: Learning to generate robotic facial expression using facial expression recognition**. Rawal et al. (Frontiers in Robotics and AI, 2022) [[paper]](https://doi.org/10.3389/frobt.2021.730317)
- **Learning gaze behaviors for balancing participation in group human-robot interactions**. Gillet et al. (Proceedings of the 17th ACM/IEEE International Conference on Human-Robot Interaction, 2022) [[paper]](https://doi.org/10.1109/hri53351.2022.9889416)
- **A Comprehensive Review of Humanoid Robots**. Sheng et al. (SmartBot, 2025) [[search]](https://scholar.google.com/scholar?q=A%20Comprehensive%20Review%20of%20Humanoid%20Robots)
- **ExFace: Expressive Facial Control for Humanoid Robots with Diffusion Transformers and Bootstrap Training**. Zhang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11245965)
- **HAPI: A Model for Learning Robot Facial Expressions from Human Preferences**. Yang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11247632)
- **EMOTION: Expressive Motion Sequence Generation for Humanoid Robots with In-Context Learning**. Huang et al. (IEEE Robotics and Automation Letters, 2025) [[paper]](https://doi.org/10.1109/lra.2025.3575983)
- **Leveraging Large Language Models in Human-Robot Interaction: A Critical Analysis of Potential and Pitfalls**. Atuhurra (arXiv preprint arXiv:2405.00693, 2024) [[paper]](https://arxiv.org/abs/2405.00693)
- **Open problems and fundamental limitations of reinforcement learning from human feedback**. Casper et al. (Transactions on Machine Learning Research, 2023) [[paper]](https://arxiv.org/abs/2307.15217)
- **RLTHF: Targeted Human Feedback for LLM Alignment**. Xu et al. (Proceedings of the 42nd International Conference on Machine Learning, 2025) [[paper]](https://arxiv.org/abs/2502.13417)
- **APRICOT: Active Preference Learning and Constraint-Aware Task Planning with LLMs**. Wang et al. (Proceedings of the 8th Conference on Robot Learning, 2024) [[paper]](https://arxiv.org/abs/2410.19656)
- **LaMI: Large language models for multi-modal human-robot interaction**. Wang et al. (Extended Abstracts of the CHI Conference on Human Factors in Computing Systems, 2024) [[paper]](https://doi.org/10.1145/3613905.3651029)

## Deployment to robotic hardware

- **ExFace: Expressive Facial Control for Humanoid Robots with Diffusion Transformers and Bootstrap Training**. Zhang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11245965)
- **Driving Animatronic Robot Facial Expression From Speech**. Li et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2024) [[paper]](https://doi.org/10.1109/iros58592.2024.10801970)

### Parameter-to-Actuator Mapping and DoF Adaptation

- **Driving Animatronic Robot Facial Expression From Speech**. Li et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2024) [[paper]](https://doi.org/10.1109/iros58592.2024.10801970)
- **ExFace: Expressive Facial Control for Humanoid Robots with Diffusion Transformers and Bootstrap Training**. Zhang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11245965)
- **ImFace++: A sophisticated nonlinear 3D morphable face model with implicit neural representations**. Zheng et al. (IEEE Transactions on Pattern Analysis and Machine Intelligence, 2025) [[paper]](https://doi.org/10.1109/tpami.2024.3480151)
- **Unlocking Human-Like Facial Expressions in Humanoid Robots: A Novel Approach for Action Unit Driven Facial Expression Disentangled Synthesis**. Liu et al. (IEEE Transactions on Robotics, 2024) [[paper]](https://doi.org/10.1109/tro.2024.3422051)
- **Exp-GAN: 3D-aware facial image generation with expression control**. Lee et al. (Proceedings of the Asian Conference on Computer Vision, 2022) [[paper]](https://doi.org/10.1007/978-3-031-26293-7_10)
- **DiffusionRig: Learning personalized priors for facial appearance editing**. Ding et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023) [[paper]](https://doi.org/10.1109/cvpr52729.2023.01225)
- **DeepSDF: Learning continuous signed distance functions for shape representation**. Park et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2019) [[paper]](https://doi.org/10.1109/cvpr.2019.00025)
- **NeRFs in Robotics: A Survey**. Wang et al. (The International Journal of Robotics Research, 2026) [[paper]](https://doi.org/10.1177/02783649251374246)
- **Enhancing Emotional Expressiveness in Biomechanics Robotic Head: A Novel Fuzzy Approach for Robotic Facial Skin's Actuators**. Trieu et al. (CMES - Computer Modeling in Engineering & Sciences, 2025) [[paper]](https://doi.org/10.32604/cmes.2025.061339)
- **Real-time emotion generation in human-robot dialogue using large language models**. Mishra et al. (Frontiers in Robotics and AI, 2023) [[paper]](https://doi.org/10.3389/frobt.2023.1271610)
- **Xpress: A system for dynamic, context-aware robot facial expressions using language models**. Antony et al. (Proceedings of the 20th ACM/IEEE International Conference on Human-Robot Interaction, 2025) [[paper]](https://doi.org/10.1109/hri61500.2025.10974045)

### Real-Time Performance and Onboard Computation

- **Driving Animatronic Robot Facial Expression From Speech**. Li et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2024) [[paper]](https://doi.org/10.1109/iros58592.2024.10801970)
- **Enhancing Emotional Expressiveness in Biomechanics Robotic Head: A Novel Fuzzy Approach for Robotic Facial Skin's Actuators**. Trieu et al. (CMES - Computer Modeling in Engineering & Sciences, 2025) [[paper]](https://doi.org/10.32604/cmes.2025.061339)
- **Smile like you mean it: Driving animatronic robotic face with learned models**. Chen et al. (Proceedings of the IEEE International Conference on Robotics and Automation, 2021) [[paper]](https://doi.org/10.1109/icra48506.2021.9560797)
- **EMOCA: Emotion Driven Monocular Face Capture and Animation**. Daně et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022) [[paper]](https://doi.org/10.1109/cvpr52688.2022.01967)
- **StyleGANEX: StyleGAN-based manipulation beyond cropped aligned faces**. Yang et al. (Proceedings of the IEEE/CVF International Conference on Computer Vision, 2023) [[paper]](https://doi.org/10.1109/iccv51070.2023.01920)
- **Unlocking Human-Like Facial Expressions in Humanoid Robots: A Novel Approach for Action Unit Driven Facial Expression Disentangled Synthesis**. Liu et al. (IEEE Transactions on Robotics, 2024) [[paper]](https://doi.org/10.1109/tro.2024.3422051)
- **Improved Denoising Diffusion Probabilistic Models**. Nichol et al. (Proceedings of the 38th International Conference on Machine Learning, 2021) [[paper]](https://arxiv.org/abs/2102.09672)
- **High-resolution image synthesis with latent diffusion models**. Rombach et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022) [[paper]](https://doi.org/10.1109/cvpr52688.2022.01042)
- **3D Gaussian splatting for real-time radiance field rendering**. Kerbl et al. (ACM Transactions on Graphics, 2023) [[paper]](https://doi.org/10.1145/3592433)
- **HeadStudio: Text to Animatable Head Avatars with 3D Gaussian Splatting**. Zhou et al. (Proceedings of the European Conference on Computer Vision, 2024) [[paper]](https://doi.org/10.1007/978-3-031-73411-3_9)

### Calibration, Physical Constraints, and Mechanical Realism

- **Facial expression realization of humanoid robot head and strain-based anthropomorphic evaluation of robot facial expressions**. Yan et al. (Biomimetics, 2024) [[paper]](https://doi.org/10.3390/biomimetics9030122)
- **AI-assisted flexible electronics in humanoid robot heads for natural and authentic facial expressions**. Dai et al. (The Innovation, 2025) [[paper]](https://doi.org/10.1016/j.xinn.2024.100752)
- **Smile like you mean it: Driving animatronic robotic face with learned models**. Chen et al. (Proceedings of the IEEE International Conference on Robotics and Automation, 2021) [[paper]](https://doi.org/10.1109/icra48506.2021.9560797)
- **Enhancing Emotional Expressiveness in Biomechanics Robotic Head: A Novel Fuzzy Approach for Robotic Facial Skin's Actuators**. Trieu et al. (CMES - Computer Modeling in Engineering & Sciences, 2025) [[paper]](https://doi.org/10.32604/cmes.2025.061339)
- **Driving Animatronic Robot Facial Expression From Speech**. Li et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2024) [[paper]](https://doi.org/10.1109/iros58592.2024.10801970)
- **Human-robot facial coexpression**. Hu et al. (Science Robotics, 2024) [[paper]](https://doi.org/10.1126/scirobotics.adi4724)
- **ImFace++: A sophisticated nonlinear 3D morphable face model with implicit neural representations**. Zheng et al. (IEEE Transactions on Pattern Analysis and Machine Intelligence, 2025) [[paper]](https://doi.org/10.1109/tpami.2024.3480151)
- **DiffusionRig: Learning personalized priors for facial appearance editing**. Ding et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023) [[paper]](https://doi.org/10.1109/cvpr52729.2023.01225)
- **NeRFs in Robotics: A Survey**. Wang et al. (The International Journal of Robotics Research, 2026) [[paper]](https://doi.org/10.1177/02783649251374246)

### Evaluation on Hardware and Iterative Improvement

- **Facial expression realization of humanoid robot head and strain-based anthropomorphic evaluation of robot facial expressions**. Yan et al. (Biomimetics, 2024) [[paper]](https://doi.org/10.3390/biomimetics9030122)
- **ExFace: Expressive Facial Control for Humanoid Robots with Diffusion Transformers and Bootstrap Training**. Zhang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11245965)
- **HAPI: A Model for Learning Robot Facial Expressions from Human Preferences**. Yang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11247632)
- **Enhancing Emotional Expressiveness in Biomechanics Robotic Head: A Novel Fuzzy Approach for Robotic Facial Skin's Actuators**. Trieu et al. (CMES - Computer Modeling in Engineering & Sciences, 2025) [[paper]](https://doi.org/10.32604/cmes.2025.061339)
- **Smile like you mean it: Driving animatronic robotic face with learned models**. Chen et al. (Proceedings of the IEEE International Conference on Robotics and Automation, 2021) [[paper]](https://doi.org/10.1109/icra48506.2021.9560797)
- **Calibrate my smile: robot learning its facial expressions through interactive play with humans**. Ilic et al. (Proceedings of the 7th International Conference on Human-Agent Interaction, 2019) [[search]](https://scholar.google.com/scholar?q=Calibrate%20my%20smile%3A%20robot%20learning%20its%20facial%20expressions%20through%20interactive%20play%20with%20humans)
- **An android for emotional interaction: Spatiotemporal validation of its facial expressions**. Sato et al. (Frontiers in Psychology, 2022) [[paper]](https://doi.org/10.3389/fpsyg.2021.800657)
- **DisControlFace: Adding Disentangled Control to Diffusion Autoencoder for One-shot Explicit Facial Image Editing**. Jia et al. (Proceedings of the 32nd ACM International Conference on Multimedia, 2024) [[paper]](https://doi.org/10.1145/3664647.3680607)
- **HeadNeRF: A real-time NeRF-based parametric head model**. Hong et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022) [[paper]](https://doi.org/10.1109/cvpr52688.2022.01973)
- **NeuS: learning neural implicit surfaces by volume rendering for multi-view reconstruction**. Wang et al. (Advances in Neural Information Processing Systems, 2021) [[paper]](https://arxiv.org/abs/2106.10689)
- **HeadStudio: Text to Animatable Head Avatars with 3D Gaussian Splatting**. Zhou et al. (Proceedings of the European Conference on Computer Vision, 2024) [[paper]](https://doi.org/10.1007/978-3-031-73411-3_9)
- **3D Gaussian splatting for real-time radiance field rendering**. Kerbl et al. (ACM Transactions on Graphics, 2023) [[paper]](https://doi.org/10.1145/3592433)
- **Facially expressive humanoid robotic face**. Faraj et al. (HardwareX, 2021) [[paper]](https://doi.org/10.1016/j.ohx.2020.e00117)
- **Driving Animatronic Robot Facial Expression From Speech**. Li et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2024) [[paper]](https://doi.org/10.1109/iros58592.2024.10801970)

## Evaluation: datasets, metrics and benchmarks

### Dataset Landscape

- **X2C: A Large-Scale Benchmark for Nuanced Humanoid Facial Expression Imitation**. Li et al. (Pattern Recognition, 2027) [[paper]](https://doi.org/10.1016/j.patcog.2026.114669)
- **Deep facial expression recognition: A survey**. Li et al. (IEEE Transactions on Affective Computing, 2022) [[paper]](https://doi.org/10.1109/taffc.2020.2981446)
- **Facial emotion expressions in human–robot interaction: A survey**. Rawal et al. (International Journal of Social Robotics, 2022) [[paper]](https://doi.org/10.1007/s12369-022-00867-0)
- **The Extended Cohn-Kanade Dataset (CK+): A complete dataset for action unit and emotion-specified expression**. Lucey et al. (Proceedings of the IEEE Computer Society Conference on Computer Vision and Pattern Recognition Workshops, 2010) [[paper]](https://doi.org/10.1109/cvprw.2010.5543262)
- **Coding facial expressions with Gabor wavelets**. Lyons et al. (Proceedings of the Third IEEE International Conference on Automatic Face and Gesture Recognition, 1998) [[paper]](https://doi.org/10.1109/afgr.1998.670949)
- **AffectNet: A database for facial expression, valence, and arousal computing in the wild**. Mollahosseini et al. (IEEE Transactions on Affective Computing, 2019) [[paper]](https://doi.org/10.1109/taffc.2017.2740923)
- **Reliable Crowdsourcing and Deep Locality-Preserving Learning for Expression Recognition in the Wild**. Li et al. (Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, 2017) [[paper]](https://doi.org/10.1109/cvpr.2017.277)
- **BP4D-Spontaneous: a high-resolution spontaneous 3D dynamic facial expression database**. Zhang et al. (Image and Vision Computing, 2014) [[paper]](https://doi.org/10.1016/j.imavis.2014.06.002)
- **DISFA: A Spontaneous Facial Action Intensity Database**. Mavadati et al. (IEEE Transactions on Affective Computing, 2013) [[paper]](https://doi.org/10.1109/t-affc.2013.4)
- **A FACS valid 3D dynamic action unit database with applications to 3D dynamic morphable facial modeling**. Cosker et al. (Proceedings of the IEEE International Conference on Computer Vision, 2011) [[paper]](https://doi.org/10.1109/iccv.2011.6126510)
- **Capture, Learning, and Synthesis of 3D Speaking Styles**. Cudeiro et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2019) [[paper]](https://doi.org/10.1109/cvpr.2019.01034)
- **ExFace: Expressive Facial Control for Humanoid Robots with Diffusion Transformers and Bootstrap Training**. Zhang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11245965)
- **Reflex dataset: A multimodal dataset of human reactions to robot failures and explanations**. Khanna et al. (Proceedings of the 20th ACM/IEEE International Conference on Human-Robot Interaction, 2025) [[paper]](https://arxiv.org/abs/2502.14185)
- **HRI-SENSE: A Multimodal Dataset on Social and Emotional Responses to Robot Behaviour**. Gucsi et al. (Proceedings of the 20th ACM/IEEE International Conference on Human-Robot Interaction, 2025) [[paper]](https://doi.org/10.1109/hri61500.2025.10973805)

### Metric Classification

- **Xpress: A system for dynamic, context-aware robot facial expressions using language models**. Antony et al. (Proceedings of the 20th ACM/IEEE International Conference on Human-Robot Interaction, 2025) [[paper]](https://doi.org/10.1109/hri61500.2025.10974045)
- **Facial emotion expressions in human–robot interaction: A survey**. Rawal et al. (International Journal of Social Robotics, 2022) [[paper]](https://doi.org/10.1007/s12369-022-00867-0)
- **Human-robot facial coexpression**. Hu et al. (Science Robotics, 2024) [[paper]](https://doi.org/10.1126/scirobotics.adi4724)
- **Facial expression realization of humanoid robot head and strain-based anthropomorphic evaluation of robot facial expressions**. Yan et al. (Biomimetics, 2024) [[paper]](https://doi.org/10.3390/biomimetics9030122)
- **X2C: A Large-Scale Benchmark for Nuanced Humanoid Facial Expression Imitation**. Li et al. (Pattern Recognition, 2027) [[paper]](https://doi.org/10.1016/j.patcog.2026.114669)
- **Facing the FACS–-using AI to evaluate and control facial action units in humanoid robot face development**. Auflem et al. (Frontiers in Robotics and AI, 2022) [[paper]](https://doi.org/10.3389/frobt.2022.887645)
- **The implementation and evaluation of individual preference in robot facial expression based on emotion estimation using biological signals**. Sripian et al. (Sensors, 2021) [[paper]](https://doi.org/10.3390/s21186322)
- **EMYS–-emotive head of a social robot**. Kędzierski et al. (International Journal of Social Robotics, 2013) [[paper]](https://doi.org/10.1007/s12369-013-0183-1)
- **ExFace: Expressive Facial Control for Humanoid Robots with Diffusion Transformers and Bootstrap Training**. Zhang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11245965)
- **A Two-Stage Facial Kinematic Control Strategy for Humanoid Robots Based on Keyframe Detection and Keypoint Cubic Spline Interpolation**. Yuan et al. (Mathematics, 2024) [[paper]](https://doi.org/10.3390/math12203278)
- **Exercising with Baxter: preliminary support for assistive social-physical human-robot interaction**. Fitter et al. (Journal of NeuroEngineering and Rehabilitation, 2020) [[paper]](https://doi.org/10.1186/s12984-020-0642-5)
- **Driving Animatronic Robot Facial Expression From Speech**. Li et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2024) [[paper]](https://doi.org/10.1109/iros58592.2024.10801970)
- **HAPI: A Model for Learning Robot Facial Expressions from Human Preferences**. Yang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11247632)

### Robot-Centered Requirements

- **HAPI: A Model for Learning Robot Facial Expressions from Human Preferences**. Yang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11247632)
- **ExFace: Expressive Facial Control for Humanoid Robots with Diffusion Transformers and Bootstrap Training**. Zhang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11245965)
- **Facial expression realization of humanoid robot head and strain-based anthropomorphic evaluation of robot facial expressions**. Yan et al. (Biomimetics, 2024) [[paper]](https://doi.org/10.3390/biomimetics9030122)
- **X2C: A Large-Scale Benchmark for Nuanced Humanoid Facial Expression Imitation**. Li et al. (Pattern Recognition, 2027) [[paper]](https://doi.org/10.1016/j.patcog.2026.114669)
- **Facing the FACS–-using AI to evaluate and control facial action units in humanoid robot face development**. Auflem et al. (Frontiers in Robotics and AI, 2022) [[paper]](https://doi.org/10.3389/frobt.2022.887645)
- **Driving Animatronic Robot Facial Expression From Speech**. Li et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2024) [[paper]](https://doi.org/10.1109/iros58592.2024.10801970)
- **A Two-Stage Facial Kinematic Control Strategy for Humanoid Robots Based on Keyframe Detection and Keypoint Cubic Spline Interpolation**. Yuan et al. (Mathematics, 2024) [[paper]](https://doi.org/10.3390/math12203278)
- **Effect of Robot Head Movement and its Timing on Human-Robot Interaction**. Lee et al. (International Journal of Social Robotics, 2025) [[paper]](https://doi.org/10.1007/s12369-024-01196-0)
- **Closing the loop in minimally supervised human–robot interaction: formative and summative feedback**. Mohan et al. (Scientific Reports, 2024) [[paper]](https://doi.org/10.1038/s41598-024-60905-x)
- **Godspeed Questionnaire Series: Translations and Usage**. Bartneck (International Handbook of Behavioral Health Assessment, 2023) [[paper]](https://doi.org/10.1007/978-3-030-89738-3_24-1)
- **Extensive assessment and evaluation methodologies on assistive social robots for modelling human–robot interaction–A review**. Sim et al. (Information Sciences, 2015) [[paper]](https://doi.org/10.1016/j.ins.2014.12.017)
- **Social context perception for mobile robots**. Nigam et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2015) [[paper]](https://doi.org/10.1109/iros.2015.7353883)
- **Learning to Make Facial Expressions**. Wu et al. (Proceedings of the IEEE 8th International Conference on Development and Learning, 2009) [[paper]](https://doi.org/10.1109/devlrn.2009.5175536)
- **Can a humanoid robot be part of the organizational workforce? a user study leveraging sentiment analysis**. Mishra et al. (Proceedings of the 28th IEEE International Conference on Robot and Human Interactive Communication, 2019) [[paper]](https://doi.org/10.1109/ro-man46459.2019.8956349)
- **Learning an animatable detailed 3D face model from in-the-wild images**. Feng et al. (ACM Transactions on Graphics, 2021) [[paper]](https://doi.org/10.1145/3450626.3459936)
- **ImFace++: A sophisticated nonlinear 3D morphable face model with implicit neural representations**. Zheng et al. (IEEE Transactions on Pattern Analysis and Machine Intelligence, 2025) [[paper]](https://doi.org/10.1109/tpami.2024.3480151)
- **Humanoid robot heads for human-robot interaction: A review**. Li et al. (Science China Technological Sciences, 2024) [[paper]](https://doi.org/10.1007/s11431-023-2493-y)

### Existing Benchmarks for Robotic Facial Expression Systems

- **Challenges in representation learning: A report on three machine learning contests**. Goodfellow et al. (Neural Networks, 2015) [[paper]](https://doi.org/10.1016/j.neunet.2014.09.005)
- **AffectNet: A database for facial expression, valence, and arousal computing in the wild**. Mollahosseini et al. (IEEE Transactions on Affective Computing, 2019) [[paper]](https://doi.org/10.1109/taffc.2017.2740923)
- **Reliable Crowdsourcing and Deep Locality-Preserving Learning for Expression Recognition in the Wild**. Li et al. (Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, 2017) [[paper]](https://doi.org/10.1109/cvpr.2017.277)
- **The Extended Cohn-Kanade Dataset (CK+): A complete dataset for action unit and emotion-specified expression**. Lucey et al. (Proceedings of the IEEE Computer Society Conference on Computer Vision and Pattern Recognition Workshops, 2010) [[paper]](https://doi.org/10.1109/cvprw.2010.5543262)
- **Emo3D: Metric and Benchmarking Dataset for 3D Facial Expression Generation from Emotion Description**. Dehghani et al. (Findings of the Association for Computational Linguistics: NAACL 2025, 2025) [[paper]](https://doi.org/10.18653/v1/2025.findings-naacl.173)
- **SynFER: Towards Boosting Facial Expression Recognition with Synthetic Data**. He et al. (Proceedings of the IEEE/CVF International Conference on Computer Vision, 2025) [[paper]](https://doi.org/10.1109/iccv51701.2025.00949)
- **FSRT: Facial scene representation transformer for face reenactment from factorized appearance head-pose and facial expression features**. Rochow et al. (Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2024) [[paper]](https://doi.org/10.1109/cvpr52733.2024.00737)
- **DiffusionAct: Controllable diffusion autoencoder for one-shot face reenactment**. Bounareli et al. (Proceedings of the 19th IEEE International Conference on Automatic Face and Gesture Recognition, 2025) [[paper]](https://doi.org/10.1109/fg61629.2025.11099159)
- **ExFace: Expressive Facial Control for Humanoid Robots with Diffusion Transformers and Bootstrap Training**. Zhang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11245965)
- **Facial expression realization of humanoid robot head and strain-based anthropomorphic evaluation of robot facial expressions**. Yan et al. (Biomimetics, 2024) [[paper]](https://doi.org/10.3390/biomimetics9030122)
- **Godspeed Questionnaire Series: Translations and Usage**. Bartneck (International Handbook of Behavioral Health Assessment, 2023) [[paper]](https://doi.org/10.1007/978-3-030-89738-3_24-1)

### Summary and Outlooks

- **Exercising with Baxter: preliminary support for assistive social-physical human-robot interaction**. Fitter et al. (Journal of NeuroEngineering and Rehabilitation, 2020) [[paper]](https://doi.org/10.1186/s12984-020-0642-5)
- **Furhat: a back-projected human-like robot head for multiparty human-machine interaction**. Al Moubayed et al. (Cognitive Behavioural Systems: COST 2102 International Training School, Dresden, Germany, February 21–26, 2011, Revised Selected Papers, 2012) [[paper]](https://doi.org/10.1007/978-3-642-34584-5_9)
- **EMYS–-emotive head of a social robot**. Kędzierski et al. (International Journal of Social Robotics, 2013) [[paper]](https://doi.org/10.1007/s12369-013-0183-1)
- **UGotMe: An Embodied System for Affective Human-Robot Interaction**. Li et al. (Proceedings of the IEEE International Conference on Robotics and Automation, 2025) [[paper]](https://doi.org/10.1109/icra55743.2025.11128819)
- **HAPI: A Model for Learning Robot Facial Expressions from Human Preferences**. Yang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11247632)
- **Can a humanoid robot be part of the organizational workforce? a user study leveraging sentiment analysis**. Mishra et al. (Proceedings of the 28th IEEE International Conference on Robot and Human Interactive Communication, 2019) [[paper]](https://doi.org/10.1109/ro-man46459.2019.8956349)
- **X2C: A Large-Scale Benchmark for Nuanced Humanoid Facial Expression Imitation**. Li et al. (Pattern Recognition, 2027) [[paper]](https://doi.org/10.1016/j.patcog.2026.114669)
- **Human-robot facial coexpression**. Hu et al. (Science Robotics, 2024) [[paper]](https://doi.org/10.1126/scirobotics.adi4724)

## Future directions

- **Humanoid Robots and Humanoid AI: Review, Perspectives and Directions**. Cao (ACM Computing Surveys, 2026) [[paper]](https://doi.org/10.1145/3770574)
- **Facial emotion expressions in human–robot interaction: A survey**. Rawal et al. (International Journal of Social Robotics, 2022) [[paper]](https://doi.org/10.1007/s12369-022-00867-0)

### Multimodal Pipelines, Adaptive Embodiment, and Humanity Modeling

- **Emotion recognition from unimodal to multimodal analysis: A review**. Ezzameli et al. (Information Fusion, 2023) [[paper]](https://doi.org/10.1016/j.inffus.2023.101847)
- **Xpress: A system for dynamic, context-aware robot facial expressions using language models**. Antony et al. (Proceedings of the 20th ACM/IEEE International Conference on Human-Robot Interaction, 2025) [[paper]](https://doi.org/10.1109/hri61500.2025.10974045)
- **Real-time emotion generation in human-robot dialogue using large language models**. Mishra et al. (Frontiers in Robotics and AI, 2023) [[paper]](https://doi.org/10.3389/frobt.2023.1271610)
- **Toward Embodied Intelligence-Enabled Human–Robot Symbiotic Manufacturing: A Large Language Model-Based Perspective**. Dong et al. (Journal of Computing and Information Science in Engineering, 2025) [[paper]](https://doi.org/10.1115/1.4068235)
- **Describe Your Facial Expressions by Linking Image Encoders and Large Language Models**. Yuan et al. (Proceedings of the British Machine Vision Conference, 2023) [[search]](https://scholar.google.com/scholar?q=Describe%20Your%20Facial%20Expressions%20by%20Linking%20Image%20Encoders%20and%20Large%20Language%20Models)
- **HAPI: A Model for Learning Robot Facial Expressions from Human Preferences**. Yang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11247632)
- **Driving Animatronic Robot Facial Expression From Speech**. Li et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2024) [[paper]](https://doi.org/10.1109/iros58592.2024.10801970)

### Perceptual and Ethical Challenges in Expressive Robot Deployment

- **ExFace: Expressive Facial Control for Humanoid Robots with Diffusion Transformers and Bootstrap Training**. Zhang et al. (Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems, 2025) [[paper]](https://doi.org/10.1109/iros60139.2025.11245965)
- **A Two-Stage Facial Kinematic Control Strategy for Humanoid Robots Based on Keyframe Detection and Keypoint Cubic Spline Interpolation**. Yuan et al. (Mathematics, 2024) [[paper]](https://doi.org/10.3390/math12203278)
- **The uncanny valley [from the field]**. Mori et al. (IEEE Robotics & Automation Magazine, 2012) [[paper]](https://doi.org/10.1109/mra.2012.2192811)
- **``You Scare Me'': The Effects of Humanoid Robot Appearance, Emotion, and Interaction Skills on Uncanny Valley Phenomenon**. Berns et al. (Actuators, 2024) [[paper]](https://doi.org/10.3390/act13100419)
- **Navigating a social world with robot partners: A quantitative cartography of the Uncanny Valley**. Mathur et al. (Cognition, 2016) [[paper]](https://doi.org/10.1016/j.cognition.2015.09.008)
- **Too Much Humanness for Human-Robot Interaction: Exposure to Highly Humanlike Robots Elicits Aversive Responding in Observers**. Strait et al. (Proceedings of the 33rd Annual ACM Conference on Human Factors in Computing Systems, 2015) [[search]](https://scholar.google.com/scholar?q=Too%20Much%20Humanness%20for%20Human-Robot%20Interaction%3A%20Exposure%20to%20Highly%20Humanlike%20Robots%20Elicits%20Aversive%20Responding%20in%20Observers)
- **Learning realistic lip motions for humanoid face robots**. Hu et al. (Science Robotics, 2026) [[search]](https://scholar.google.com/scholar?q=Learning%20realistic%20lip%20motions%20for%20humanoid%20face%20robots)
- **To err is human (-like): Effects of robot gesture on perceived anthropomorphism and likability**. Salem et al. (International Journal of Social Robotics, 2013) [[paper]](https://doi.org/10.1007/s12369-013-0196-9)
- **Human perceptions of social robot deception behaviors: an exploratory analysis**. Rosero et al. (Frontiers in Robotics and AI, 2024) [[paper]](https://doi.org/10.3389/frobt.2024.1409712)
- **Gender shades: Intersectional accuracy disparities in commercial gender classification**. Buolamwini et al. (Proceedings of the Conference on Fairness, Accountability and Transparency, 2018) [[search]](https://scholar.google.com/scholar?q=Gender%20shades%3A%20Intersectional%20accuracy%20disparities%20in%20commercial%20gender%20classification)
- **The global landscape of AI ethics guidelines**. Jobin et al. (Nature Machine Intelligence, 2019) [[search]](https://scholar.google.com/scholar?q=The%20global%20landscape%20of%20AI%20ethics%20guidelines)

## Related paper pages

- [Topic page: expressive humanoid faces](https://codezx6.github.io/topics/humanoid-facial-expression.html)
- [Survey page with summary, FAQ and BibTeX](https://codezx6.github.io/papers/expressive-humanoid-faces-survey.html)
- [PhysioSER: speech emotion recognition deployed on a humanoid robot](https://codezx6.github.io/papers/physioser.html)
- [DUET: emotion-controllable speech synthesis deployed on the Ameca robot](https://codezx6.github.io/papers/duet.html)

## Contributing

Pull requests that add relevant papers (title, venue, year, DOI or arXiv link) are welcome.
