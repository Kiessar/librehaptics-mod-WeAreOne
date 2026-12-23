# EventForge extraction report - we-are-one

source: dump/we-are-one\dump.cs
generated: 2026-12-19T09:45:42 by eventforge 0.1.0

types: 14338   methods: 90202   candidates: 1293   kept: 1293

## Categories

| category | events | best |
|---|---|---|
| ui | 440 | FlatHeads.LvlEditorLoadMainMenu.ClickLoadMainMenu (0.84) |
| progression | 248 | FlatHeads.PlatformLeaderboardManager.SubmitScore (0.77) |
| impact | 242 | FPSWalkerEnhanced.OnControllerColliderHit (0.99) |
| death | 92 | FlatHeads.PlayerClone.Die (0.80) |
| combat | 76 | FlatHeads.Enemy_AnimationSpawnBullet.OnReloadSpawnBullet (0.81) |
| movement | 74 | DG.Tweening.DOTweenModulePhysics.DOJump (0.80) |
| item | 64 | FlatHeads.LevelEditorTutorial.OnHideInventory (0.67) |
| signal | 25 | FlatHeads.ActivationListener.OnActivate (0.45) |
| damage | 16 | FlatHeads.DamagableBase.TakeDamage (0.99) |
| status | 16 | FlatHeads.ExplodeObject.FreezeRigidbody (0.70) |

## Player candidates

- none found (declare the player type by hand in events.json -> "player")

## Top 60 events overall

| score | id | category | signature |
|---|---|---|---|
| 0.99 | `FPSWalkerEnhanced.OnControllerColliderHit` | impact | `private void OnControllerColliderHit(ControllerColliderHit hit)` |
| 0.99 | `FlatHeads.AdditionalGrabHintArea.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.Boomerang.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.Bullet.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.ColliderEvents.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.ColliderEvents.OnCollisionExit` | impact | `private void OnCollisionExit(Collision collision)` |
| 0.99 | `FlatHeads.ColliderEvents.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.ColliderEvents.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `FlatHeads.DamagableBase.TakeDamage` | damage | `public void TakeDamage(int amount, Vector3 damagePosition)` |
| 0.99 | `FlatHeads.DeactivateBulletsOutOfBounds.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.DynamicSpawnPointSeed.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.EnemyTunnel.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.FirePipe.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.HotPotato.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.HotPotatoGoalZone.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.IntroductionThrowArea.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.IntroductionThrowArea.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `FlatHeads.ItemCage.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `FlatHeads.LavaWall.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.LvlEditorFloor.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.LvlEditorPathPointMovable.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.Magazine.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision other)` |
| 0.99 | `FlatHeads.Magazine.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.MagazineSocket.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.MagazineSocket.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `FlatHeads.SapBullet.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision other)` |
| 0.99 | `FlatHeads.Shield.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.Shield.TakeDamage` | damage | `public void TakeDamage(int amount, Vector3 damagePosition)` |
| 0.99 | `FlatHeads.SimpleGrabbable.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision other)` |
| 0.99 | `FlatHeads.SimpleGrabber.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.SimpleGrabber.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `FlatHeads.Slingshot.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.Slingshot.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `FlatHeads.SlowdownArea.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.SlowdownArea.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `FlatHeads.SnapSpot.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.StunEnemies.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision other)` |
| 0.99 | `FlatHeads.ThrowableCopyClone.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision other)` |
| 0.99 | `FlatHeads.TutorialThrowArea.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.WeaponOrMagLeaveArea.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.96 | `Cinemachine.CinemachineTriggerAction.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision other)` |
| 0.96 | `Cinemachine.CinemachineTriggerAction.OnCollisionEnter2D` | impact | `private void OnCollisionEnter2D(Collision2D other)` |
| 0.96 | `Cinemachine.CinemachineTriggerAction.OnCollisionExit` | impact | `private void OnCollisionExit(Collision other)` |
| 0.96 | `Cinemachine.CinemachineTriggerAction.OnCollisionExit2D` | impact | `private void OnCollisionExit2D(Collision2D other)` |
| 0.96 | `Cinemachine.CinemachineTriggerAction.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.96 | `Cinemachine.CinemachineTriggerAction.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.96 | `FMODUnity.EventHandler.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.96 | `FMODUnity.EventHandler.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.96 | `FMODUnity.StudioBankLoader.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.96 | `FMODUnity.StudioBankLoader.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.96 | `OVRGrabber.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider otherCollider)` |
| 0.96 | `OVRGrabber.OnTriggerExit` | impact | `private void OnTriggerExit(Collider otherCollider)` |
| 0.96 | `Oculus.Platform.Samples.VrHoops.DetectBasket.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.96 | `Oculus.Platform.Samples.VrHoops.DetectBasket.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.96 | `Oculus.Platform.Samples.VrHoops.P2PNetworkBall.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.96 | `Valve.VR.InteractionSystem.Arrow.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.96 | `Valve.VR.InteractionSystem.Balloon.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.96 | `Valve.VR.InteractionSystem.BalloonHapticBump.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision other)` |
| 0.96 | `Valve.VR.InteractionSystem.DestroyOnTriggerEnter.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider collider)` |
| 0.96 | `Valve.VR.InteractionSystem.FireSource.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |

## combat (76)

| score | id | signature |
|---|---|---|
| 0.81 | `FlatHeads.Enemy_AnimationSpawnBullet.OnReloadSpawnBullet` | (UnityEvent field) |
| 0.80 | `FlatHeads.Enemy_AnimationSpawnBullet.ReloadSpawnBullet` | `private void ReloadSpawnBullet()` |
| 0.78 | `FlatHeads.GrabBehaviour.OnShoot` | `public virtual void OnShoot()` |
| 0.78 | `FlatHeads.GrabBehaviour.OnShootInputDown` | `public virtual void OnShootInputDown()` |
| 0.75 | `FlatHeads.EnemyAdvancedShooter.ShootBullet` | `private void ShootBullet(Vector3 offset, int i)` |
| 0.73 | `FlatHeads.Enemy.OnEnemyShoot` | `public void OnEnemyShoot()` |
| 0.73 | `FlatHeads.Enemy.OnEnemyShootAnimStart` | `public void OnEnemyShootAnimStart()` |
| 0.73 | `FlatHeads.PistolBase.OnShootInputDown` | `public override void OnShootInputDown()` |
| 0.73 | `FlatHeads.SapGun.OnShoot` | `public override void OnShoot()` |
| 0.72 | `FlatHeads.Bullet.ReflectBullet` | `private void ReflectBullet(Collision collision)` |
| 0.72 | `FlatHeads.GrabbableTestRecord.OnShoot` | `private void OnShoot()` |
| 0.70 | `FlatHeads.BaseShooter.Shoot` | `public virtual void Shoot()` |
| 0.70 | `FlatHeads.LevelEndFlowers.ReloadLevel` | `public void ReloadLevel()` |
| 0.70 | `RobotOvenFireAnimation.PlayOvenFireAnimation` | `public void PlayOvenFireAnimation()` |
| 0.68 | `FlatHeads.Bullet.OnDestroyBullet` | `protected virtual void OnDestroyBullet(GameObject collisionObj)` |
| 0.67 | `FlatHeads.PistolBase.PlayReloadAnimations` | `private void PlayReloadAnimations(bool reverse)` |
| 0.66 | `FlatHeads.Bullet.DestroyBullet` | `public void DestroyBullet(GameObject collisionObj)` |
| 0.65 | `FlatHeads.EnemyAdvancedShooter.Shoot` | `public override void Shoot()` |
| 0.65 | `FlatHeads.EnemySerializer.DecreaseShootSpeed` | `public void DecreaseShootSpeed()` |
| 0.65 | `FlatHeads.EnemySerializer.IncreaseShootSpeed` | `public void IncreaseShootSpeed()` |
| 0.65 | `FlatHeads.Enemy_AnimationSpawnBullet.OnStartReload` | (UnityEvent field) |
| 0.65 | `SROptions.ReloadCurrentScene` | `public void ReloadCurrentScene()` |
| 0.64 | `FlatHeads.Enemy_AnimationSpawnBullet.StartReload` | `private void StartReload()` |
| 0.64 | `FlatHeads.LvlEditorReloadSceneBtn.ActuallyReloadLevel` | `private void ActuallyReloadLevel()` |
| 0.62 | `FlatHeads.BossBattleStage1Part2.TurnOffFire` | `public void TurnOffFire()` |
| 0.62 | `FlatHeads.BossBattleStage2.TurnOffFire` | `public void TurnOffFire()` |
| 0.62 | `FlatHeads.BossBattleStage3Part2.TurnOffFire` | `public void TurnOffFire()` |
| 0.62 | `FlatHeads.BossBattleStage4Part2.TurnOffFire` | `public void TurnOffFire()` |
| 0.61 | `FlatHeads.MagazineSerializer.DecreaseBulletCount` | `public void DecreaseBulletCount()` |
| 0.61 | `FlatHeads.MagazineSerializer.IncreaseBulletCount` | `public void IncreaseBulletCount()` |
| 0.59 | `FlatHeads.EnemyState_Shoot.EvaluateShoot` | `private void EvaluateShoot()` |
| 0.59 | `FlatHeads.PistolBase.ReloadHaptics` | `private void ReloadHaptics()` |
| 0.59 | `FlatHeads.PistolBase.Shoot` | `protected virtual void Shoot()` |
| 0.59 | `FlatHeads.PistolBase.ShootHaptics` | `private void ShootHaptics()` |
| 0.59 | `FlatHeads.SapGun.Shoot` | `private void Shoot()` |
| 0.59 | `FlatHeads.TutorialBasics.ShowReloadHint` | `private IEnumerator ShowReloadHint(Magazine magazine)` |
| 0.59 | `FlatHeads.TutorialLevelFailChecker.CantShootAnymore` | `private bool CantShootAnymore()` |
| 0.57 | `FlatHeads.EnemyState_Shoot.ApplyRandAimError` | `private void ApplyRandAimError()` |
| 0.55 | `FlatHeads.BaseShooter.CoLogBullet` | `private IEnumerator CoLogBullet(Transform spawnedBullet, Rigidbody rb, int tickDelay)` |
| 0.55 | `OVR.OpenVR.CVRChaperone.ReloadInfo` | `public void ReloadInfo()` |
| 0.55 | `OVR.OpenVR.CVRChaperoneSetup.ReloadFromDisk` | `public void ReloadFromDisk(EChaperoneConfigFile configFile)` |
| 0.55 | `Valve.VR.CVRChaperone.ReloadInfo` | `public void ReloadInfo()` |
| 0.55 | `Valve.VR.CVRChaperoneSetup.ReloadFromDisk` | `public void ReloadFromDisk(EChaperoneConfigFile configFile)` |
| 0.54 | `ModIOBrowser.Implementation.HomeModListItem_Overlay.ReloadImage` | `private void ReloadImage()` |
| 0.54 | `ModIOBrowser.Implementation.SearchResultListItem_Overlay.ReloadImage` | `private void ReloadImage()` |
| 0.51 | `FlatHeads.BossBattleStage1Part2.CoTurnFireOff` | `private IEnumerator CoTurnFireOff(FireTurnOffGroup group)` |
| 0.51 | `FlatHeads.BossBattleStage2.CoTurnFireOff` | `private IEnumerator CoTurnFireOff(FireTurnOffGroup group)` |
| 0.51 | `FlatHeads.BossBattleStage3Part2.CoTurnFireOff` | `private IEnumerator CoTurnFireOff(FireTurnOffGroup group)` |
| 0.51 | `FlatHeads.BossBattleStage4Part2.CoTurnFireOff` | `private IEnumerator CoTurnFireOff(FireTurnOffGroup group)` |
| 0.51 | `Cinemachine.RuntimeUtility.SphereCastIgnoreTag` | `public static bool SphereCastIgnoreTag(Vector3 rayStart, float radius, Vector3 dir, out RaycastHit hitInfo, float rayLength, int layerMask, in string ignoreTag)` |
| 0.51 | `UnityEngine.Physics.SphereCastAll(Ray,float,float,int)` | `public static RaycastHit[] SphereCastAll(Ray ray, float radius, float maxDistance, int layerMask)` |
| 0.51 | `UnityEngine.Physics.SphereCastAll(Ray,float,float,int,QueryTriggerInteraction)` | `public static RaycastHit[] SphereCastAll(Ray ray, float radius, float maxDistance, int layerMask, QueryTriggerInteraction queryTriggerInteraction)` |
| 0.51 | `UnityEngine.Physics.SphereCastAll(Vector3,float,Vector3,float,int,QueryTriggerInteraction)` | `public static RaycastHit[] SphereCastAll(Vector3 origin, float radius, Vector3 direction, float maxDistance, int layerMask, QueryTriggerInteraction queryTriggerInteraction)` |
| 0.51 | `UnityEngine.Physics.SphereCastNonAlloc` | `public static int SphereCastNonAlloc(Vector3 origin, float radius, Vector3 direction, RaycastHit[] results, float maxDistance, int layerMask, QueryTriggerInteraction queryTriggerInteraction)` |
| 0.49 | `Oculus.Platform.Samples.VrHoops.Player.ShootBall` | `protected GameObject ShootBall()` |
| 0.49 | `Unity.XR.OpenVR.OpenVRLoader.CleanupReloadWatcher` | `private void CleanupReloadWatcher()` |
| 0.49 | `Unity.XR.OpenVR.OpenVRLoader.WatchForReload` | `private void WatchForReload()` |
| 0.49 | `UnityEngine.InputSystem.InputManager.RestoreDevicesAfterDomainReloadIfNecessary` | `private void RestoreDevicesAfterDomainReloadIfNecessary()` |
| 0.49 | `UnityEngine.InputSystem.InputManager.WarnAboutDevicesFailingToRecreateAfterDomainReload` | `private void WarnAboutDevicesFailingToRecreateAfterDomainReload()` |
| 0.49 | `UnityEngine.Rendering.VolumeManager.ReloadBaseTypes` | `private void ReloadBaseTypes()` |
| ... | 16 more | |

## damage (16)

| score | id | signature |
|---|---|---|
| 0.99 | `FlatHeads.DamagableBase.TakeDamage` | `public void TakeDamage(int amount, Vector3 damagePosition)` |
| 0.99 | `FlatHeads.Shield.TakeDamage` | `public void TakeDamage(int amount, Vector3 damagePosition)` |
| 0.83 | `FlatHeads.DamagableBase.OnTakeDamage` | (UnityEvent field) |
| 0.80 | `FlatHeads.TutorialWitheredSproutlingKill.OnBodyHit` | `private void OnBodyHit(Collider obj)` |
| 0.77 | `FlatHeads.HotPotato.DoExplosionDamage` | `private void DoExplosionDamage()` |
| 0.74 | `FPSWalkerEnhanced.FallingDamageAlert` | `private void FallingDamageAlert(float fallDistance)` |
| 0.73 | `Valve.VR.InteractionSystem.ArcheryTarget.onTakeDamage` | (UnityEvent field) |
| 0.72 | `Valve.VR.InteractionSystem.ArcheryTarget.ApplyDamage` | `private void ApplyDamage()` |
| 0.72 | `Valve.VR.InteractionSystem.ArcheryTarget.OnDamageTaken` | `private void OnDamageTaken()` |
| 0.72 | `Valve.VR.InteractionSystem.Balloon.ApplyDamage` | `private void ApplyDamage()` |
| 0.60 | `FlatHeads.ScreenshotButton.TakeActualScreenshot` | `private void TakeActualScreenshot(string path)` |
| 0.47 | `FlatHeads.ScreenshotButton.CoTakeScreenshot` | `private IEnumerator CoTakeScreenshot()` |
| 0.46 | `OVR.OpenVR.CVRScreenshots.TakeStereoScreenshot` | `public EVRScreenshotError TakeStereoScreenshot(ref uint pOutScreenshotHandle, string pchPreviewFilename, string pchVRFilename)` |
| 0.46 | `SteamVR_Utils.TakeStereoScreenshot` | `public static void TakeStereoScreenshot(uint screenshotHandle, GameObject target, int cellSize, float ipd, ref string previewFilename, ref string VRFilename)` |
| 0.46 | `Valve.VR.CVRScreenshots.TakeStereoScreenshot` | `public EVRScreenshotError TakeStereoScreenshot(ref uint pOutScreenshotHandle, string pchPreviewFilename, string pchVRFilename)` |
| 0.45 | `UnityEngine.XR.Interaction.Toolkit.XRRayInteractor.UpdateUIHitIndex` | `private void UpdateUIHitIndex()` |

## death (92)

| score | id | signature |
|---|---|---|
| 0.80 | `FlatHeads.PlayerClone.Die` | `public void Die()` |
| 0.78 | `DG.Tweening.DOTweenAnimation.DOKill` | `public override void DOKill()` |
| 0.78 | `DG.Tweening.DOTweenAnimation.DOKillAllById` | `public void DOKillAllById(string id)` |
| 0.78 | `DG.Tweening.DOTweenAnimation.DOKillById` | `public void DOKillById(string id)` |
| 0.75 | `FlatHeads.DamagableBase.Death` | (UnityEvent field) |
| 0.75 | `FlatHeads.DamagableBase.UndoDeath` | (UnityEvent field) |
| 0.70 | `SROptions.KillAllEnemies` | `public void KillAllEnemies()` |
| 0.69 | `FlatHeads.Bulls_Eye.Die` | `private void Die()` |
| 0.69 | `FlatHeads.Enemy.Die` | `private void Die()` |
| 0.68 | `DG.Tweening.DOTweenPath.DOKill` | `public override void DOKill()` |
| 0.68 | `DG.Tweening.DOTweenPath.DOKillAllById` | `public void DOKillAllById(string id)` |
| 0.68 | `DG.Tweening.DOTweenModuleAudio.DOKill` | `public static int DOKill(AudioMixer target, bool complete = False)` |
| 0.64 | `FlatHeads.TutorialIntermediate.CheckIfHalfEnemiesDead` | `private IEnumerator CheckIfHalfEnemiesDead()` |
| 0.63 | `DG.Tweening.TweenParams.OnKill` | `public TweenParams OnKill(TweenCallback action)` |
| 0.62 | `FlatHeads.PhysicsSceneHandler.DestroyPhysicsScene` | `public void DestroyPhysicsScene()` |
| 0.60 | `System.Diagnostics.Process.Kill` | `public void Kill()` |
| 0.60 | `DG.Tweening.DOTweenModuleUnityVersion.AsyncWaitForKill` | `public static Task AsyncWaitForKill(Tween t)` |
| 0.60 | `DG.Tweening.DOTweenModuleUnityVersion.WaitForKill` | `public static CustomYieldInstruction WaitForKill(Tween t, bool returnCustomYieldInstruction)` |
| 0.58 | `DG.Tweening.ShortcutExtensions.DOKill(Component,bool complete =)` | `public static int DOKill(Component target, bool complete = False)` |
| 0.58 | `DG.Tweening.ShortcutExtensions.DOKill(Material,bool complete =)` | `public static int DOKill(Material target, bool complete = False)` |
| 0.57 | `FlatHeads.SpawnpointSerializer.DestroyLineRenderer` | `public void DestroyLineRenderer()` |
| 0.57 | `FlatHeads.UndoableStep_Create.DestroyStep` | `public void DestroyStep()` |
| 0.57 | `FlatHeads.UndoableStep_Delete.DestroyStep` | `public void DestroyStep()` |
| 0.57 | `FlatHeads.UndoableStep_RotateAndMove.DestroyStep` | `public void DestroyStep()` |
| 0.56 | `FlatHeads.Bullet.DestroySound` | `private void DestroySound()` |
| 0.56 | `FlatHeads.OverviewIcon.DestroyThis` | `private void DestroyThis()` |
| 0.55 | `DG.Tweening.TweenExtensions.Kill` | `public static void Kill(Tween t, bool complete = False)` |
| 0.55 | `UnityEngine.Experimental.Rendering.Universal.LibTessDotNet.MeshUtils.KillEdge` | `public static void KillEdge(MeshUtils.Edge eDel)` |
| 0.55 | `UnityEngine.Experimental.Rendering.Universal.LibTessDotNet.MeshUtils.KillFace` | `public static void KillFace(MeshUtils.Face fDel, MeshUtils.Face newLFace)` |
| 0.55 | `UnityEngine.Experimental.Rendering.Universal.LibTessDotNet.MeshUtils.KillVertex` | `public static void KillVertex(MeshUtils.Vertex vDel, MeshUtils.Vertex newOrg)` |
| 0.55 | `CinemachineMixer.OnPlayableDestroy` | `public override void OnPlayableDestroy(Playable playable)` |
| 0.55 | `UnityEngine.Playables.PlayableBehaviour.OnPlayableDestroy` | `public virtual void OnPlayableDestroy(Playable playable)` |
| 0.55 | `UnityEngine.Timeline.ActivationControlPlayable.OnPlayableDestroy` | `public override void OnPlayableDestroy(Playable playable)` |
| 0.55 | `UnityEngine.Timeline.ActivationMixerPlayable.OnPlayableDestroy` | `public override void OnPlayableDestroy(Playable playable)` |
| 0.55 | `UnityEngine.Timeline.BasicPlayableBehaviour.OnPlayableDestroy` | `public virtual void OnPlayableDestroy(Playable playable)` |
| 0.55 | `UnityEngine.Timeline.DirectorControlPlayable.OnPlayableDestroy` | `public override void OnPlayableDestroy(Playable playable)` |
| 0.55 | `UnityEngine.Timeline.PrefabControlPlayable.OnPlayableDestroy` | `public override void OnPlayableDestroy(Playable playable)` |
| 0.54 | `DG.Tweening.Core.DOTweenComponent.WaitForKill` | `internal IEnumerator WaitForKill(Tween t)` |
| 0.54 | `System.Net.WebConnectionStream.KillBuffer` | `internal void KillBuffer()` |
| 0.52 | `TMPro.TMP_SubMesh.DestroySelf` | `public void DestroySelf()` |
| 0.50 | `DG.Tweening.DOTween.Kill(object,bool complete =)` | `public static int Kill(object targetOrId, bool complete = False)` |
| 0.50 | `DG.Tweening.DOTween.Kill(object,object,bool complete =)` | `public static int Kill(object target, object id, bool complete = False)` |
| 0.50 | `DG.Tweening.DOTween.KillAll(bool complete =)` | `public static int KillAll(bool complete = False)` |
| 0.50 | `DG.Tweening.DOTween.KillAll(bool,object[])` | `public static int KillAll(bool complete, object[] idsOrTargetsToExclude)` |
| 0.50 | `DG.Tweening.TweenExtensions.WaitForKill` | `public static YieldInstruction WaitForKill(Tween t)` |
| 0.47 | `UnityEngine.InputSystem.EnhancedTouch.TouchSimulation.Destroy` | `public static void Destroy()` |
| 0.47 | `CinemachineVolumeSettings.VcamExtraState.DestroyProfileCopy` | `public void DestroyProfileCopy()` |
| 0.47 | `ObjectController.ObjectControl.Destroy` | `public void Destroy()` |
| 0.47 | `ObjectController.ObjectControl.DestroyImmediate` | `public void DestroyImmediate()` |
| 0.47 | `Technie.PhysicsCreator.Hull.Destroy` | `public void Destroy()` |
| 0.47 | `UnityEngine.IntegratedSubsystem.Destroy` | `public void Destroy()` |
| 0.47 | `UnityEngine.Rendering.VolumeManager.DestroyStack` | `public void DestroyStack(VolumeStack stack)` |
| 0.47 | `UnityEngine.Subsystem.Destroy` | `public void Destroy()` |
| 0.46 | `OVROverlay.DestroyLayer` | `private void DestroyLayer()` |
| 0.46 | `OVROverlay.DestroyLayerTextures` | `private void DestroyLayerTextures()` |
| 0.46 | `OVRPassthroughLayer.DestroySurfaceGeometries` | `private void DestroySurfaceGeometries(bool addBackToDeferredQueue = False)` |
| 0.46 | `OVRSceneLoader.DestroyAllGameObjects` | `private void DestroyAllGameObjects()` |
| 0.46 | `Valve.VR.InteractionSystem.RenderModel.DestroyHand` | `protected virtual void DestroyHand()` |
| 0.42 | `Bhaptics.SDK2.BhapticsLibrary.Destroy` | `public static void Destroy()` |
| 0.42 | `Cinemachine.RuntimeUtility.DestroyObject` | `public static void DestroyObject(Object obj)` |
| ... | 32 more | |

## impact (242)

| score | id | signature |
|---|---|---|
| 0.99 | `FPSWalkerEnhanced.OnControllerColliderHit` | `private void OnControllerColliderHit(ControllerColliderHit hit)` |
| 0.99 | `FlatHeads.AdditionalGrabHintArea.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.Boomerang.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.Bullet.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.ColliderEvents.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.ColliderEvents.OnCollisionExit` | `private void OnCollisionExit(Collision collision)` |
| 0.99 | `FlatHeads.ColliderEvents.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.ColliderEvents.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `FlatHeads.DeactivateBulletsOutOfBounds.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.DynamicSpawnPointSeed.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.EnemyTunnel.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.FirePipe.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.HotPotato.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.HotPotatoGoalZone.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.IntroductionThrowArea.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.IntroductionThrowArea.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `FlatHeads.ItemCage.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `FlatHeads.LavaWall.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.LvlEditorFloor.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.LvlEditorPathPointMovable.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.Magazine.OnCollisionEnter` | `private void OnCollisionEnter(Collision other)` |
| 0.99 | `FlatHeads.Magazine.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.MagazineSocket.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.MagazineSocket.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `FlatHeads.SapBullet.OnCollisionEnter` | `private void OnCollisionEnter(Collision other)` |
| 0.99 | `FlatHeads.Shield.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.SimpleGrabbable.OnCollisionEnter` | `private void OnCollisionEnter(Collision other)` |
| 0.99 | `FlatHeads.SimpleGrabber.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.SimpleGrabber.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `FlatHeads.Slingshot.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.Slingshot.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `FlatHeads.SlowdownArea.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.SlowdownArea.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `FlatHeads.SnapSpot.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `FlatHeads.StunEnemies.OnCollisionEnter` | `private void OnCollisionEnter(Collision other)` |
| 0.99 | `FlatHeads.ThrowableCopyClone.OnCollisionEnter` | `private void OnCollisionEnter(Collision other)` |
| 0.99 | `FlatHeads.TutorialThrowArea.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `FlatHeads.WeaponOrMagLeaveArea.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.96 | `Cinemachine.CinemachineTriggerAction.OnCollisionEnter` | `private void OnCollisionEnter(Collision other)` |
| 0.96 | `Cinemachine.CinemachineTriggerAction.OnCollisionEnter2D` | `private void OnCollisionEnter2D(Collision2D other)` |
| 0.96 | `Cinemachine.CinemachineTriggerAction.OnCollisionExit` | `private void OnCollisionExit(Collision other)` |
| 0.96 | `Cinemachine.CinemachineTriggerAction.OnCollisionExit2D` | `private void OnCollisionExit2D(Collision2D other)` |
| 0.96 | `Cinemachine.CinemachineTriggerAction.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.96 | `Cinemachine.CinemachineTriggerAction.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.96 | `FMODUnity.EventHandler.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.96 | `FMODUnity.EventHandler.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.96 | `FMODUnity.StudioBankLoader.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.96 | `FMODUnity.StudioBankLoader.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.96 | `OVRGrabber.OnTriggerEnter` | `private void OnTriggerEnter(Collider otherCollider)` |
| 0.96 | `OVRGrabber.OnTriggerExit` | `private void OnTriggerExit(Collider otherCollider)` |
| 0.96 | `Oculus.Platform.Samples.VrHoops.DetectBasket.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.96 | `Oculus.Platform.Samples.VrHoops.DetectBasket.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.96 | `Oculus.Platform.Samples.VrHoops.P2PNetworkBall.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.96 | `Valve.VR.InteractionSystem.Arrow.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.96 | `Valve.VR.InteractionSystem.Balloon.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.96 | `Valve.VR.InteractionSystem.BalloonHapticBump.OnCollisionEnter` | `private void OnCollisionEnter(Collision other)` |
| 0.96 | `Valve.VR.InteractionSystem.DestroyOnTriggerEnter.OnTriggerEnter` | `private void OnTriggerEnter(Collider collider)` |
| 0.96 | `Valve.VR.InteractionSystem.FireSource.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.96 | `Valve.VR.InteractionSystem.HandCollider.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.94 | `FlatHeads.LvlSettingsHoverInfoText.OnObjectCollisionEnter` | `public void OnObjectCollisionEnter()` |
| ... | 182 more | |

## item (64)

| score | id | signature |
|---|---|---|
| 0.67 | `FlatHeads.LevelEditorTutorial.OnHideInventory` | `private void OnHideInventory()` |
| 0.65 | `Valve.VR.InteractionSystem.ItemPackageSpawner.pickupEvent` | (UnityEvent field) |
| 0.63 | `UnityEngine.EventSystems.EventTrigger.OnDrop` | `public virtual void OnDrop(PointerEventData eventData)` |
| 0.62 | `FlatHeads.IntroductionLevel2.OnGrabItem` | `private void OnGrabItem()` |
| 0.62 | `FlatHeads.IntroductionLevel2.OnReleaseItem` | `private void OnReleaseItem()` |
| 0.62 | `FlatHeads.TutorialBasics.OnGrabItem` | `private void OnGrabItem()` |
| 0.62 | `FlatHeads.TutorialBasics.OnReleaseItem` | `private void OnReleaseItem()` |
| 0.62 | `FlatHeads.TutorialIntermediate.OnGrabItem` | `private void OnGrabItem()` |
| 0.62 | `FlatHeads.TutorialIntermediate.OnReleaseItem` | `private void OnReleaseItem()` |
| 0.60 | `Michsky.UI.Dark.CustomDropdown.CreateNewItem` | `public void CreateNewItem()` |
| 0.55 | `System.GC.Collect` | `public static void Collect()` |
| 0.55 | `CustomDropdown.Item.OnItemSelection` | (UnityEvent field) |
| 0.54 | `FlatHeads.TutorialAdvanced.CheckIfItemStolen` | `private void CheckIfItemStolen(ValueTuple<SimpleGrabber, SimpleGrabber> info)` |
| 0.54 | `FlatHeads.TutorialAdvanced.RevertSetupItemStealingCheck` | `private void RevertSetupItemStealingCheck()` |
| 0.54 | `FlatHeads.TutorialAdvanced.SetupItemStealingCheck` | `private void SetupItemStealingCheck()` |
| 0.54 | `System.Data.XSDSchema.CollectElementsAnnotations(XmlSchema)` | `private void CollectElementsAnnotations(XmlSchema schema)` |
| 0.54 | `System.Data.XSDSchema.CollectElementsAnnotations(XmlSchema,ArrayList)` | `private void CollectElementsAnnotations(XmlSchema schema, ArrayList schemaList)` |
| 0.53 | `TMPro.TMPro_EventManager.ON_DRAG_AND_DROP_MATERIAL_CHANGED` | `public static void ON_DRAG_AND_DROP_MATERIAL_CHANGED(GameObject sender, Material currentMaterial, Material newMaterial)` |
| 0.52 | `UnityEngine.Timeline.AnimationPlayableAsset.OnUpgradeFromVersion` | `private void OnUpgradeFromVersion(int oldVersion)` |
| 0.52 | `UnityEngine.Timeline.AnimationTrack.OnUpgradeFromVersion` | `internal override void OnUpgradeFromVersion(int oldVersion)` |
| 0.52 | `UnityEngine.Timeline.TrackAsset.OnUpgradeFromVersion` | `internal virtual void OnUpgradeFromVersion(int oldVersion)` |
| 0.52 | `Valve.VR.InteractionSystem.ItemPackageSpawner.TakeBackItem` | `private void TakeBackItem(Hand hand)` |
| 0.50 | `ICSharpCode.SharpZipLib.Zip.Compression.Streams.StreamManipulator.DropBits` | `public void DropBits(int bitCount)` |
| 0.50 | `Valve.VR.InteractionSystem.ItemPackageSpawner.dropEvent` | (UnityEvent field) |
| 0.49 | `System.GC.InternalCollect` | `private static void InternalCollect(int generation)` |
| 0.49 | `System.Net.WebSockets.ManagedWebSocket.ConsumeFromBuffer` | `private void ConsumeFromBuffer(int count)` |
| 0.49 | `UnityEngine.XR.Interaction.Toolkit.XRRig.UpgradeTrackingOriginModeToRequest` | `private void UpgradeTrackingOriginModeToRequest()` |
| 0.49 | `UnityEngine.XR.Interaction.Toolkit.XRRig.UpgradeTrackingSpaceToTrackingOriginMode` | `private void UpgradeTrackingSpaceToTrackingOriginMode()` |
| 0.47 | `DebugUI.Container.OnItemAdded` | `protected virtual void OnItemAdded(ObservableList<DebugUI.Widget> sender, ListChangedEventArgs<DebugUI.Widget> e)` |
| 0.47 | `DebugUI.Container.OnItemRemoved` | `protected virtual void OnItemRemoved(ObservableList<DebugUI.Widget> sender, ListChangedEventArgs<DebugUI.Widget> e)` |
| 0.47 | `DebugUI.Panel.OnItemAdded` | `protected virtual void OnItemAdded(ObservableList<DebugUI.Widget> sender, ListChangedEventArgs<DebugUI.Widget> e)` |
| 0.47 | `DebugUI.Panel.OnItemRemoved` | `protected virtual void OnItemRemoved(ObservableList<DebugUI.Widget> sender, ListChangedEventArgs<DebugUI.Widget> e)` |
| 0.47 | `System.Threading.Tasks.TaskScheduler.NotifyWorkItemProgress` | `internal virtual void NotifyWorkItemProgress()` |
| 0.47 | `System.Threading.Tasks.ThreadPoolTaskScheduler.NotifyWorkItemProgress` | `internal override void NotifyWorkItemProgress()` |
| 0.47 | `TMPro.TMP_Dropdown.OnSelectItem` | `private void OnSelectItem(Toggle toggle)` |
| 0.47 | `UnityEngine.UI.Dropdown.OnSelectItem` | `private void OnSelectItem(Toggle toggle)` |
| 0.46 | `System.Xml.Schema.XsdBuilder.BuildSimpleTypeList_ItemType` | `private static void BuildSimpleTypeList_ItemType(XsdBuilder builder, string value)` |
| 0.45 | `GameAnalyticsSDK.State.GAState.HasAvailableResourceItemType` | `public static bool HasAvailableResourceItemType(string _itemType)` |
| 0.45 | `GameAnalyticsSDK.Validators.GAValidator.ValidateResourceItemTypes` | `public static bool ValidateResourceItemTypes(string[] resourceItemTypes)` |
| 0.45 | `Microsoft.Win32.KeyHandler.Drop` | `public static void Drop(RegistryKey rkey)` |
| 0.45 | `ModIOBrowser.Implementation.CollectionModListItem.ConnectNavigationToItemBelow` | `public void ConnectNavigationToItemBelow(CollectionModListItem below)` |
| 0.45 | `ModIOBrowser.Implementation.Home.FeaturedItemSelect` | `public void FeaturedItemSelect(bool state)` |
| 0.45 | `ModIOBrowser.SelectionManager.SelectMostRecentStillActivatedUiItem` | `public void SelectMostRecentStillActivatedUiItem(bool force = False)` |
| 0.45 | `Oculus.Platform.CAPI.ovr_IAP_ConsumePurchase` | `public static ulong ovr_IAP_ConsumePurchase(string sku)` |
| 0.45 | `Oculus.Platform.IAP.ConsumePurchase` | `public static Request ConsumePurchase(string sku)` |
| 0.45 | `System.Threading.Tasks.CompletionActionInvoker.ExecuteWorkItem` | `public void ExecuteWorkItem()` |
| 0.45 | `TimelineClip.TimelineClipUpgrade.UpgradeClipInFromGlobalToLocal` | `public static void UpgradeClipInFromGlobalToLocal(TimelineClip clip)` |
| 0.44 | `GameAnalyticsSDK.Wrapper.GA_Wrapper.configureAvailableResourceItemTypes` | `private static void configureAvailableResourceItemTypes(string list)` |
| 0.44 | `Plugins.mod.io.UI.Examples.ExampleTitleScene.SetupTranslationDropDown` | `private IEnumerator SetupTranslationDropDown()` |
| 0.44 | `TMPro.TMP_FontAsset.UpgradeFontAsset` | `internal void UpgradeFontAsset()` |
| 0.44 | `TMPro.TMP_FontAsset.UpgradeGlyphAdjustmentTableToFontFeatureTable` | `private void UpgradeGlyphAdjustmentTableToFontFeatureTable()` |
| 0.44 | `TMPro.TMP_SpriteAsset.UpgradeSpriteAsset` | `private void UpgradeSpriteAsset()` |
| 0.44 | `UnityEngine.Experimental.TerrainAPI.TerrainUtility.CollectTerrains` | `internal static TerrainUtility.TerrainGroups CollectTerrains(bool onlyAutoConnectedTerrains = True)` |
| 0.44 | `UnityEngine.Rendering.UI.DebugUIHandlerCanvas.SelectNextItem` | `private void SelectNextItem()` |
| 0.44 | `UnityEngine.Rendering.UI.DebugUIHandlerCanvas.SelectPreviousItem` | `private void SelectPreviousItem()` |
| 0.44 | `UnityEngine.Timeline.TimelineAsset.UpgradeToLatestVersion` | `private void UpgradeToLatestVersion()` |
| 0.44 | `UnityEngine.Timeline.TimelineClip.UpgradeToLatestVersion` | `private void UpgradeToLatestVersion()` |
| 0.44 | `UnityEngine.Timeline.TrackAsset.UpgradeToLatestVersion` | `private void UpgradeToLatestVersion()` |
| 0.44 | `UnityEngine.XR.Interaction.Toolkit.XRGrabInteractable.Drop` | `protected virtual void Drop()` |
| 0.44 | `UnityEngine.XR.Interaction.Toolkit.XRGrabInteractable.SetupRigidbodyDrop` | `protected virtual void SetupRigidbodyDrop(Rigidbody rigidbody)` |
| ... | 4 more | |

## movement (74)

| score | id | signature |
|---|---|---|
| 0.80 | `DG.Tweening.DOTweenModulePhysics.DOJump` | `public static Sequence DOJump(Rigidbody target, Vector3 endValue, float jumpPower, int numJumps, float duration, bool snapping = False)` |
| 0.80 | `DG.Tweening.DOTweenModulePhysics2D.DOJump` | `public static Sequence DOJump(Rigidbody2D target, Vector2 endValue, float jumpPower, int numJumps, float duration, bool snapping = False)` |
| 0.80 | `DG.Tweening.DOTweenModuleUI.DOJumpAnchorPos` | `public static Sequence DOJumpAnchorPos(RectTransform target, Vector2 endValue, float jumpPower, int numJumps, float duration, bool snapping = False)` |
| 0.76 | `FlatHeads.LevelEditorTutorial.ClickNextToStartPlayerTeleportStep` | `private void ClickNextToStartPlayerTeleportStep()` |
| 0.72 | `FlatHeads.Hintsystem.OnTeleportToOverview` | `private void OnTeleportToOverview()` |
| 0.72 | `FlatHeads.IntroductionLevel2.OnTeleportToOverviewWon` | `private void OnTeleportToOverviewWon()` |
| 0.72 | `FlatHeads.LevelEditorRateLevel.OnTeleportToOverviewLevelIsWon` | `private void OnTeleportToOverviewLevelIsWon()` |
| 0.72 | `FlatHeads.LevelEditorTutorial.OnTeleport` | `private void OnTeleport(LocomotionSystem obj)` |
| 0.72 | `FlatHeads.LevelEndFlowers.OnTeleportToOverview` | `private void OnTeleportToOverview()` |
| 0.72 | `FlatHeads.LevelEndScreens.OnTeleportToOverviewLevelIsWon` | `private void OnTeleportToOverviewLevelIsWon()` |
| 0.72 | `FlatHeads.TutorialPlayground.OnTeleportToOverview` | `private void OnTeleportToOverview()` |
| 0.72 | `FlatHeads.Vignette.OnTeleportToOverview` | `private void OnTeleportToOverview()` |
| 0.70 | `FlatHeads.SpawnSelectionSystem.TeleportPlayerToOverview` | `public void TeleportPlayerToOverview()` |
| 0.70 | `DG.Tweening.ShortcutExtensions.DOJump` | `public static Sequence DOJump(Transform target, Vector3 endValue, float jumpPower, int numJumps, float duration, bool snapping = False)` |
| 0.70 | `DG.Tweening.ShortcutExtensions.DOLocalJump` | `public static Sequence DOLocalJump(Transform target, Vector3 endValue, float jumpPower, int numJumps, float duration, bool snapping = False)` |
| 0.70 | `FlatHeads.TutorialHint.FinishStep` | `public void FinishStep()` |
| 0.70 | `FlatHeads.TutorialHint_Addition.OnStartStep` | `public void OnStartStep()` |
| 0.70 | `FlatHeads.TutorialStepDisplay.FinishStep` | `public void FinishStep()` |
| 0.67 | `FlatHeads.SpawnPoint.OnTeleportToOverview` | `private void OnTeleportToOverview()` |
| 0.65 | `FlatHeads.SpawnPoint.Teleport` | `public void Teleport(TeleportRequest request)` |
| 0.65 | `FlatHeads.SpawnSelectionSystem.CoWaitForFadeAndTeleportToOverview` | `public IEnumerator CoWaitForFadeAndTeleportToOverview()` |
| 0.64 | `FlatHeads.LevelEditorTutorial.UpdateCamAttachmentOnTeleport` | `private void UpdateCamAttachmentOnTeleport(TeleportRequest obj)` |
| 0.64 | `FlatHeads.SpawnSelectionSystem.TryFadeAndTeleportOnLastRun` | `private void TryFadeAndTeleportOnLastRun()` |
| 0.64 | `FlatHeads.TutorialHint_Addition.OnActualStartStep` | `protected virtual void OnActualStartStep()` |
| 0.62 | `FlatHeads.TutorialHint.StartStep` | `public void StartStep()` |
| 0.62 | `FlatHeads.TutorialStepDisplay.StartStep` | `public void StartStep()` |
| 0.60 | `OVRPlayerController.Jump` | `public bool Jump()` |
| 0.60 | `Valve.VR.InteractionSystem.HandCollider.TeleportTo` | `public void TeleportTo(Vector3 position, Quaternion rotation)` |
| 0.60 | `Valve.VR.InteractionSystem.Teleport.CancelTeleportHint` | `public void CancelTeleportHint()` |
| 0.60 | `Valve.VR.InteractionSystem.Teleport.HideTeleportPointer` | `public void HideTeleportPointer()` |
| 0.60 | `Valve.VR.InteractionSystem.Teleport.ShowTeleportHint` | `public void ShowTeleportHint()` |
| 0.60 | `Valve.VR.InteractionSystem.TeleportMarkerBase.TeleportPlayer` | `public virtual void TeleportPlayer(Vector3 pointedAtPosition)` |
| 0.60 | `FlatHeads.SpawnPoint.GenerateTeleportRequest` | `public bool GenerateTeleportRequest(XRBaseInteractor interactor, RaycastHit raycastHit, ref TeleportRequest teleportRequest)` |
| 0.59 | `FlatHeads.BossBattleStage2.CoTeleportToSpawnpoint` | `private IEnumerator CoTeleportToSpawnpoint(GameObject spawnedSpawnpoint)` |
| 0.59 | `FlatHeads.BossBattleStage3Part2.CoTeleportToSpawnpoint` | `private IEnumerator CoTeleportToSpawnpoint(GameObject spawnedSpawnpoint)` |
| 0.59 | `FlatHeads.LvlEditorLocomotionInput.CoTeleportInput` | `private IEnumerator CoTeleportInput()` |
| 0.57 | `FlatHeads.TutorialHint.OnAlternativeStep` | (UnityEvent field) |
| 0.57 | `FlatHeads.TutorialHint.OnFinishStep` | (UnityEvent field) |
| 0.57 | `FlatHeads.TutorialHint.OnStartStep` | (UnityEvent field) |
| 0.57 | `FlatHeads.TutorialStepDisplay.OnAlternativeStep` | (UnityEvent field) |
| 0.57 | `FlatHeads.TutorialStepDisplay.OnFinishStep` | (UnityEvent field) |
| 0.57 | `FlatHeads.TutorialStepDisplay.OnStartStep` | (UnityEvent field) |
| 0.56 | `FlatHeads.LevelEditorTutorial.IncreaseStepDisplay` | `private void IncreaseStepDisplay()` |
| 0.56 | `FlatHeads.TutorialHint.AlternativeStep` | `private void AlternativeStep()` |
| 0.56 | `FlatHeads.TutorialStepDisplay.AlternativeStep` | `private void AlternativeStep()` |
| 0.56 | `FlatHeads.TutorialStepDisplay.CloseThisStep` | `private void CloseThisStep()` |
| 0.55 | `UnityEngine.XR.Interaction.Toolkit.TeleportationProvider.TeleportInstantly` | `public void TeleportInstantly(TeleportRequest teleportRequest)` |
| 0.55 | `Valve.VR.InteractionSystem.Teleport.IsEligibleForTeleport` | `public bool IsEligibleForTeleport(Hand hand)` |
| 0.55 | `Valve.VR.InteractionSystem.TeleportPoint.TeleportToScene` | `public void TeleportToScene()` |
| 0.54 | `FlatHeads.SpawnPoint.CanTeleport` | `private bool CanTeleport(XRBaseInteractor interactor, out TeleportRequest request)` |
| 0.54 | `System.Linq.Expressions.Interpreter.LabelInfo.ValidateJump` | `private void ValidateJump(LabelScopeInfo reference)` |
| 0.54 | `System.Text.RegularExpressions.RegexWriter.PatchJump` | `internal void PatchJump(int Offset, int jumpDest)` |
| 0.54 | `Valve.VR.InteractionSystem.Teleport.InitiateTeleportFade` | `private void InitiateTeleportFade()` |
| 0.54 | `Valve.VR.InteractionSystem.Teleport.TeleportPlayer` | `private void TeleportPlayer()` |
| 0.54 | `Valve.VR.InteractionSystem.Teleport.TryTeleportPlayer` | `private void TryTeleportPlayer()` |
| 0.54 | `Valve.VR.InteractionSystem.Teleport.UpdateTeleportColors` | `private void UpdateTeleportColors()` |
| 0.52 | `FlatHeads.LvlEditorRayInteractor.CreateUndoMoveRotStep` | `public static void CreateUndoMoveRotStep(Dictionary<LvlEditorMovable, Vector3> startPositions, Dictionary<LvlEditorMovable, Quaternion> startRots)` |
| 0.51 | `FlatHeads.MovablePlatform.SmootherStep` | `private float SmootherStep(float t)` |
| 0.50 | `UnityEngine.XR.Interaction.Toolkit.TeleportationProvider.QueueTeleportRequest` | `public virtual bool QueueTeleportRequest(TeleportRequest teleportRequest)` |
| 0.49 | `System.Linq.Expressions.Interpreter.InterpretedFrame.IsJumpHappened` | `internal bool IsJumpHappened()` |
| ... | 14 more | |

## progression (248)

| score | id | signature |
|---|---|---|
| 0.77 | `FlatHeads.PlatformLeaderboardManager.SubmitScore` | `public void SubmitScore(int score, string leaderboardName)` |
| 0.76 | `FlatHeads.LevelEndScreens.HideWinAndLoseScreens` | `private void HideWinAndLoseScreens()` |
| 0.72 | `FlatHeads.StatsManager.CalculateLevelScore` | `public int CalculateLevelScore()` |
| 0.70 | `Oculus.Platform.Samples.VrHoops.RemotePlayer.ReceiveRemoteScore` | `public void ReceiveRemoteScore(uint score)` |
| 0.70 | `FlatHeads.BossBattleStage1Part2.FinishLevel` | `public void FinishLevel()` |
| 0.70 | `FlatHeads.LvlSettingsHoverInfoText.OnLevelDurationEnter` | `public void OnLevelDurationEnter()` |
| 0.70 | `FlatHeads.MessengerHelper.OnLevelWasLoaded_old` | `public void OnLevelWasLoaded_old(int unused)` |
| 0.70 | `FlatHeads.SpawnSelectionSystem.PlayLevelWonEffects` | `public void PlayLevelWonEffects()` |
| 0.69 | `Oculus.Platform.Samples.SimplePlatformSample.DataEntry.achievementUnlockCallback` | `private void achievementUnlockCallback(Message msg)` |
| 0.69 | `Oculus.Platform.Samples.SimplePlatformSample.DataEntry.unlockAchievement` | `private void unlockAchievement(string achievementName)` |
| 0.68 | `DG.Tweening.DOTweenAnimation.DOComplete` | `public override void DOComplete()` |
| 0.67 | `FlatHeads.AnalyticsManager.OnSpawnPointOverwrite` | `private void OnSpawnPointOverwrite()` |
| 0.67 | `FlatHeads.LevelNameScreen.OnSpawnPointUsed` | `private void OnSpawnPointUsed(SpawnPoint spawnPoint)` |
| 0.65 | `FlatHeads.DynamicSpawnPointSeed.DisableSpawnFunctionality` | `public void DisableSpawnFunctionality()` |
| 0.65 | `FlatHeads.ItemSpawnerRunListener.SpawnNext` | `public void SpawnNext()` |
| 0.65 | `FlatHeads.LevelButton.Unlock` | `public void Unlock()` |
| 0.65 | `FlatHeads.ModIOBaker.SpawnLightingPrefab` | `public void SpawnLightingPrefab()` |
| 0.65 | `FlatHeads.PerformanceMeasurementMode.EnableAndUnlock` | `public void EnableAndUnlock()` |
| 0.65 | `FlatHeads.ScaleDuringRun.SpawnFirstTime` | `public void SpawnFirstTime()` |
| 0.65 | `FlatHeads.SpawnSelectionSystem.EnableSpawnSelection` | `public void EnableSpawnSelection()` |
| 0.65 | `FlatHeads.ThrowableCopyClone.SpawnCopyClone` | `public void SpawnCopyClone(Vector3 pos)` |
| 0.64 | `FlatHeads.CurrentLevelScreen.OnNewLevelSelected` | `private void OnNewLevelSelected(LevelMetaInfo newSelectedLvl)` |
| 0.64 | `FlatHeads.LevelEditorLoadMenu.OnLevelButtonPointerEnter` | `private void OnLevelButtonPointerEnter(string lvlFilePath)` |
| 0.64 | `FlatHeads.LevelEditorLoadMenu.OnLevelButtonPointerExit` | `private void OnLevelButtonPointerExit()` |
| 0.64 | `FlatHeads.LevelEditorTutorial.OnOpenLevelSettings` | `private void OnOpenLevelSettings()` |
| 0.64 | `FlatHeads.LevelEndScreens.OnLevelLost` | `private void OnLevelLost()` |
| 0.64 | `FlatHeads.LevelEndScreens.OnLevelWon` | `private void OnLevelWon()` |
| 0.64 | `FlatHeads.LevelMusic.OnLevelLostInstant` | `private void OnLevelLostInstant()` |
| 0.64 | `FlatHeads.LevelMusic.OnLevelWon` | `private void OnLevelWon()` |
| 0.64 | `FlatHeads.LevelSelection.OnLevelButtonPointerEnter` | `private void OnLevelButtonPointerEnter(LevelMetaInfo lvl)` |
| 0.64 | `FlatHeads.LevelSelection.OnLevelButtonPointerExit` | `private void OnLevelButtonPointerExit()` |
| 0.64 | `FlatHeads.LevelSelection.OnNewLevelSelected` | `private void OnNewLevelSelected(LevelMetaInfo newSelectedLvl)` |
| 0.64 | `FlatHeads.LevelSwitcherCanvas.OnLevelEnd` | `private void OnLevelEnd()` |
| 0.64 | `FlatHeads.LvlEditorSpawnpointConnector.OnLoadedLevel` | `private void OnLoadedLevel()` |
| 0.64 | `FlatHeads.LvlEditorUploadEndscreen.OnLevelWon` | `private void OnLevelWon()` |
| 0.64 | `FlatHeads.MainMenu.OnNewLevelSelected` | `private void OnNewLevelSelected(LevelMetaInfo arg1)` |
| 0.64 | `FlatHeads.SoundManager.OnLevelWasLoaded` | `private void OnLevelWasLoaded(int level)` |
| 0.64 | `FlatHeads.StatsManager.OnLevelWon` | `private void OnLevelWon()` |
| 0.64 | `FlatHeads.TutorialWitheredSproutlingKill.OnLevelStart` | `private void OnLevelStart()` |
| 0.64 | `FlatHeads.TutorialWitheredSproutlingKill.OnLevelWon` | `private void OnLevelWon()` |
| 0.64 | `FlatHeads.VoiceLines.TriggerLevelLostLine` | `private void TriggerLevelLostLine()` |
| 0.64 | `FlatHeads.VoiceLines.TriggerLevelWonLine` | `private void TriggerLevelWonLine()` |
| 0.62 | `Oculus.Platform.Samples.VrHoops.P2PManager.SendScoreUpdate` | `public void SendScoreUpdate(uint score)` |
| 0.62 | `FlatHeads.AnalyticsManager.LevelLost` | `public void LevelLost()` |
| 0.62 | `FlatHeads.AnalyticsManager.StartNewLevel` | `public void StartNewLevel(string levelName)` |
| 0.62 | `FlatHeads.BossBattleStage2.LevelFinished` | `public void LevelFinished()` |
| 0.62 | `FlatHeads.BossBattleStage3Part2.LevelFinished` | `public void LevelFinished()` |
| 0.62 | `FlatHeads.BossBattleStage4Part2.LevelWon` | `public void LevelWon()` |
| 0.62 | `FlatHeads.GameManager.DisableRestartLevelFlowers` | `public void DisableRestartLevelFlowers()` |
| 0.62 | `FlatHeads.GameManager.EnableRestartLevelFlowers` | `public void EnableRestartLevelFlowers()` |
| 0.62 | `FlatHeads.GameManager.LevelWon` | `public void LevelWon()` |
| 0.62 | `FlatHeads.GameManager.StartLevel` | `public void StartLevel()` |
| 0.62 | `FlatHeads.LevelEndFlowers.LoadNextLevel` | `public void LoadNextLevel()` |
| 0.62 | `FlatHeads.LevelExporter.UploadLevel` | `public void UploadLevel(string fullFileName)` |
| 0.62 | `FlatHeads.LoadLevelsHelper.LoadNextLevel` | `public void LoadNextLevel(float delay = 0)` |
| 0.62 | `FlatHeads.LvlEditorUploadEndscreen.UploadLevel` | `public void UploadLevel()` |
| 0.62 | `FlatHeads.PlayerClone.DisableRestartLevelFlower` | `public void DisableRestartLevelFlower()` |
| 0.62 | `FlatHeads.PlayerClone.EnableRestartLevelFlower` | `public void EnableRestartLevelFlower()` |
| 0.62 | `FlatHeads.SpawnSelectionSystem.MoveOverviewToLevelWonPosition` | `public void MoveOverviewToLevelWonPosition()` |
| 0.62 | `FlatHeads.SpawnSelectionSystem.StopLevelWonEffects` | `public void StopLevelWonEffects()` |
| ... | 188 more | |

## signal (25)

| score | id | signature |
|---|---|---|
| 0.45 | `FlatHeads.ActivationListener.OnActivate` | (UnityEvent field) |
| 0.45 | `FlatHeads.ActivationListener.OnDeactivate` | (UnityEvent field) |
| 0.45 | `FlatHeads.AnalyticsPrompt.OnAnalyticsAcceptOrDecline` | (UnityEvent field) |
| 0.45 | `FlatHeads.AnalyticsPrompt.OnNoPrefFound` | (UnityEvent field) |
| 0.45 | `FlatHeads.ExplodeableDoor.onExploded` | (UnityEvent field) |
| 0.45 | `FlatHeads.OverviewFlower.onInteractionFinished` | (UnityEvent field) |
| 0.45 | `FlatHeads.PhysicsButton.OnButtonHold` | (UnityEvent field) |
| 0.45 | `FlatHeads.PointerEvents.onPointerDown` | (UnityEvent field) |
| 0.45 | `FlatHeads.PointerEvents.onPointerUp` | (UnityEvent field) |
| 0.45 | `FlatHeads.PowerFuse.OnFuseRemoved` | (UnityEvent field) |
| 0.45 | `FlatHeads.TutorialHint.OnStartDisplay` | (UnityEvent field) |
| 0.45 | `FlatHeads.TutorialStepDisplay.OnStartDelayed` | (UnityEvent field) |
| 0.45 | `FlatHeads.TutorialStepDisplay.OnStartup` | (UnityEvent field) |
| 0.45 | `FlatHeads.VRKeyboard.OnHide` | (UnityEvent field) |
| 0.45 | `FlatHeads.VRKeyboard.OnShow` | (UnityEvent field) |
| 0.45 | `FlatHeads.VoiceLines.OnFirstLineFinished` | (UnityEvent field) |
| 0.45 | `FlatHeads.WeaponOrMagLeaveArea.OnGrabbableLeave` | (UnityEvent field) |
| 0.45 | `I2.Loc.CustomLocalizeCallback._OnLocalize` | (UnityEvent field) |
| 0.45 | `I2.Loc.Localize.LocalizeEvent` | (UnityEvent field) |
| 0.45 | `Michsky.UI.Dark.HoldKeyEvent.holdAction` | (UnityEvent field) |
| 0.45 | `Michsky.UI.Dark.HoldKeyEvent.releaseAction` | (UnityEvent field) |
| 0.45 | `Michsky.UI.Dark.PressKeyEvent.pressAction` | (UnityEvent field) |
| 0.45 | `Michsky.UI.Dark.SwitchManager.OffEvents` | (UnityEvent field) |
| 0.45 | `Michsky.UI.Dark.SwitchManager.OnEvents` | (UnityEvent field) |
| 0.45 | `Michsky.UI.Dark.TimedEvent.timerAction` | (UnityEvent field) |

## status (16)

| score | id | signature |
|---|---|---|
| 0.70 | `FlatHeads.ExplodeObject.FreezeRigidbody` | `public void FreezeRigidbody()` |
| 0.70 | `FlatHeads.ExplodeObject.UnFreezeRigidbody` | `public void UnFreezeRigidbody()` |
| 0.67 | `FlatHeads.Enemy.Stun` | `public void Stun(float stunDuration)` |
| 0.67 | `FlatHeads.EnemyState_Stunned.ResetStunDuration` | `public void ResetStunDuration()` |
| 0.66 | `FlatHeads.SpawnSelectionSystem.SlowMo` | `private IEnumerator SlowMo(float duration)` |
| 0.55 | `System.Runtime.Remoting.Contexts.Context.Freeze` | `public virtual void Freeze()` |
| 0.54 | `Valve.VR.InteractionSystem.CircularDrive.Freeze` | `private void Freeze(Hand hand)` |
| 0.54 | `Valve.VR.InteractionSystem.CircularDrive.UnFreeze` | `private void UnFreeze()` |
| 0.50 | `UnityEngine.ProBuilder.MeshOperations.MeshTransform.FreezeScaleTransform` | `public static void FreezeScaleTransform(ProBuilderMesh mesh)` |
| 0.50 | `Valve.VR.InteractionSystem.CircularDrive.onFrozenDistanceThreshold` | (UnityEvent field) |
| 0.47 | `UnityEngine.Rigidbody.Sleep` | `public void Sleep()` |
| 0.44 | `ICSharpCode.SharpZipLib.Checksum.BZip2Crc.SlowUpdateLoop` | `private void SlowUpdateLoop(byte[] data, int offset, int end)` |
| 0.44 | `ICSharpCode.SharpZipLib.Checksum.Crc32.SlowUpdateLoop` | `private void SlowUpdateLoop(byte[] data, int offset, int end)` |
| 0.44 | `ICSharpCode.SharpZipLib.Zip.Compression.Streams.OutputWindow.SlowRepeat` | `private void SlowRepeat(int repStart, int length, int distance)` |
| 0.44 | `System.Xml.XmlTextReaderImpl.ParseAttributeValueSlow` | `private void ParseAttributeValueSlow(int curPos, char quoteChar, XmlTextReaderImpl.NodeData attr)` |
| 0.42 | `System.Threading.Thread.Sleep` | `public static void Sleep(int millisecondsTimeout)` |

## ui (440)

| score | id | signature |
|---|---|---|
| 0.84 | `FlatHeads.LvlEditorLoadMainMenu.ClickLoadMainMenu` | `private void ClickLoadMainMenu()` |
| 0.78 | `FlatHeads.ButtonSound.OnPointerClick` | `public void OnPointerClick(PointerEventData eventData)` |
| 0.78 | `FlatHeads.ButtonSoundCustomizable.OnPointerClick` | `public void OnPointerClick(PointerEventData eventData)` |
| 0.78 | `FlatHeads.LevelEditorSaveLevelMenu.OnSaveBtnClick` | `public void OnSaveBtnClick()` |
| 0.78 | `Michsky.UI.Dark.UIElementSound.OnPointerClick` | `public void OnPointerClick(PointerEventData eventData)` |
| 0.74 | `FlatHeads.LevelEditorTutorial.ClickNextToStartSelectGroupStep` | `private void ClickNextToStartSelectGroupStep()` |
| 0.74 | `FlatHeads.LevelEditorTutorial.ClickNextToStartSelectStep` | `private void ClickNextToStartSelectStep()` |
| 0.73 | `DG.Tweening.DOTweenAnimation.DOPause` | `public override void DOPause()` |
| 0.73 | `DG.Tweening.DOTweenAnimation.DOPauseAllById` | `public void DOPauseAllById(string id)` |
| 0.73 | `DG.Tweening.DOTweenAnimation.DOTogglePause` | `public override void DOTogglePause()` |
| 0.73 | `FlatHeads.DropdownSound.OnOptionHover` | `public void OnOptionHover()` |
| 0.72 | `FlatHeads.AnalyticsPrompt.OnNoButtonClick` | `private void OnNoButtonClick()` |
| 0.72 | `FlatHeads.AnalyticsPrompt.OnYesButtonClick` | `private void OnYesButtonClick()` |
| 0.72 | `FlatHeads.BackToEditorButton.OnClick` | `private void OnClick()` |
| 0.72 | `FlatHeads.ControllerStateSwitcher.OnPauseEnd` | `private void OnPauseEnd()` |
| 0.72 | `FlatHeads.CurrentLevelScreen.OnLeftBtnClick` | `private void OnLeftBtnClick()` |
| 0.72 | `FlatHeads.CurrentLevelScreen.OnRightBtnClick` | `private void OnRightBtnClick()` |
| 0.72 | `FlatHeads.HideRendererInPause.OnPauseEnd` | `private void OnPauseEnd()` |
| 0.72 | `FlatHeads.HideRendererInPause.OnPauseStart` | `private void OnPauseStart()` |
| 0.72 | `FlatHeads.Hintsystem.OnPauseEnd` | `private void OnPauseEnd()` |
| 0.72 | `FlatHeads.Hintsystem.OnPauseStart` | `private void OnPauseStart()` |
| 0.72 | `FlatHeads.IntroductionLevel.OnPauseEnd` | `private void OnPauseEnd()` |
| 0.72 | `FlatHeads.IntroductionLevel.OnPauseStart` | `private void OnPauseStart()` |
| 0.72 | `FlatHeads.IntroductionLevel2.OnPauseEnd` | `private void OnPauseEnd()` |
| 0.72 | `FlatHeads.IntroductionLevel2.OnPauseStart` | `private void OnPauseStart()` |
| 0.72 | `FlatHeads.LevelButton.OnClick` | `private void OnClick()` |
| 0.72 | `FlatHeads.LevelEditorCurrentLevel.OnClickDelete` | `private void OnClickDelete()` |
| 0.72 | `FlatHeads.LevelEditorCurrentLevel.OnClickLoad` | `private void OnClickLoad()` |
| 0.72 | `FlatHeads.LevelEditorLoadMenu.OnSortBtnClick` | `private void OnSortBtnClick()` |
| 0.72 | `FlatHeads.LevelEditorMenu.OnFaqBtnClick` | `private void OnFaqBtnClick()` |
| 0.72 | `FlatHeads.LevelEditorMenu.OnTutorialBtnClick` | `private void OnTutorialBtnClick()` |
| 0.72 | `FlatHeads.LevelEditorRateLevel.OnClickClose` | `private void OnClickClose()` |
| 0.72 | `FlatHeads.LevelEditorRateLevel.OnClickDownvote` | `private void OnClickDownvote()` |
| 0.72 | `FlatHeads.LevelEditorRateLevel.OnClickUpvote` | `private void OnClickUpvote()` |
| 0.72 | `FlatHeads.LevelMusic.OnPauseEnd` | `private void OnPauseEnd()` |
| 0.72 | `FlatHeads.LevelMusic.OnPauseStart` | `private void OnPauseStart()` |
| 0.72 | `FlatHeads.LevelSwitcherCanvas.OnClick` | `private void OnClick()` |
| 0.72 | `FlatHeads.LoadNextLevelButton.OnClick` | `private void OnClick()` |
| 0.72 | `FlatHeads.LvlEditorButtonSounds.OnClick` | `private void OnClick()` |
| 0.72 | `FlatHeads.LvlEditorContextMenu.OnClickCloseFullContext` | `private void OnClickCloseFullContext()` |
| 0.72 | `FlatHeads.LvlEditorContextMenu.OnClickDeleteBtn` | `private void OnClickDeleteBtn()` |
| 0.72 | `FlatHeads.LvlEditorContextMenu.OnClickFullContext` | `private void OnClickFullContext()` |
| 0.72 | `FlatHeads.LvlEditorLoadLvlButton.OnButtonClick` | `private void OnButtonClick()` |
| 0.72 | `FlatHeads.LvlEditorPlayLvlButton.OnClick` | `private void OnClick()` |
| 0.72 | `FlatHeads.LvlEditorPrompt.OnClickAccept` | `private void OnClickAccept()` |
| 0.72 | `FlatHeads.LvlEditorPrompt.OnClickDeny` | `private void OnClickDeny()` |
| 0.72 | `FlatHeads.LvlEditorReloadSceneBtn.OnClick` | `private void OnClick()` |
| 0.72 | `FlatHeads.LvlEditorResetViewBtn.OnClick` | `private void OnClick()` |
| 0.72 | `FlatHeads.LvlEditorSettingsMenu.OnEnvironmentClickLeft` | `private void OnEnvironmentClickLeft()` |
| 0.72 | `FlatHeads.LvlEditorSettingsMenu.OnEnvironmentClickRight` | `private void OnEnvironmentClickRight()` |
| 0.72 | `FlatHeads.MainMenuPause.EndPause` | `private void EndPause()` |
| 0.72 | `FlatHeads.OpenWebsiteLink.OnClick` | `private void OnClick()` |
| 0.72 | `FlatHeads.ReloadCurrentSceneButton.OnClick` | `private void OnClick()` |
| 0.72 | `FlatHeads.ScreenshotButton.OnClick` | `private void OnClick()` |
| 0.72 | `FlatHeads.SendAnalyticsOnClickButton.OnClick` | `private void OnClick()` |
| 0.72 | `FlatHeads.SerializedMagazineCountVisu.OnClickDecrease` | `private void OnClickDecrease()` |
| 0.72 | `FlatHeads.SerializedMagazineCountVisu.OnClickIncrease` | `private void OnClickIncrease()` |
| 0.72 | `FlatHeads.UnpauseButton.OnClick` | `private void OnClick()` |
| 0.72 | `FlatHeads.VoiceLines.OnPauseEnd` | `private void OnPauseEnd()` |
| 0.72 | `FlatHeads.VoiceLines.OnPauseStart` | `private void OnPauseStart()` |
| ... | 380 more | |

