# LAB9_SEC_ANDROID


```
╭─mobexler@Mobexler ~/Downloads  
╰─➤  docker pull drozerdocker/drozer:latest                                                                                                                                                             1 ↵
latest: Pulling from drozerdocker/drozer
f18232174bc9: Pull complete 
c598d96b115c: Pull complete 
4b2e414df108: Pull complete 
4f4fb700ef54: Pull complete 
Digest: sha256:0e66b2bfb71d7668dae2e447b3764f22029b30b3e6366c25b108e543bc7af238
Status: Downloaded newer image for drozerdocker/drozer:latest
docker.io/drozerdocker/drozer:latest
╭─mobexler@Mobexler ~/Downloads  
╰─➤  curl -L https://github.com/ReversecLabs/drozer-agent/releases/latest/download/drozer-agent.apk \                                                                                                   8 ↵
  -o ~/drozer-agent.apk
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0     0    0     0    0     0      0      0 --:--:--  0:00:01 --:--:--     0
100 7866k  100 7866k    0     0  81875      0  0:01:38  0:01:38 --:--:-- 45926
╭─mobexler@Mobexler ~/Downloads  
╰─➤  adb install ~/drozer-agent.apk
Success
╭─mobexler@Mobexler ~/Downloads  
╰─➤  adb forward tcp:31415 tcp:31415
╭─mobexler@Mobexler ~/Downloads  
╰─➤  adb forward --list
192.168.56.101:5555 tcp:31415 tcp:31415

╭─mobexler@Mobexler ~/Downloads  
╰─➤  docker run --net host -it drozerdocker/drozer console connect --server 127.0.0.1
Selecting 1e57de3f12e3dfaa (unknown unknown 9)

            ..                    ..:.
           ..o..                  .r..
            ..a..  . ....... .  ..nd
              ro..idsnemesisand..pr
              .otectorandroidsneme.
           .,sisandprotectorandroids+.
         ..nemesisandprotectorandroidsn:.
        .emesisandprotectorandroidsnemes..
      ..isandp,..,rotecyayandro,..,idsnem.
      .isisandp..rotectorandroid..snemisis.
      ,andprotectorandroidsnemisisandprotec.
     .torandroidsnemesisandprotectorandroid.
     .snemisisandprotectorandroidsnemesisan:
     .dprotectorandroidsnemesisandprotector.

drozer Console (v3.1.0)
dz> 

```

<img width="796" height="1000" alt="image" src="https://github.com/user-attachments/assets/be1cfa00-6919-4cc1-83da-1d37196712a8" />
<img width="524" height="919" alt="image" src="https://github.com/user-attachments/assets/5484a0c3-2216-48ce-a6ef-f4a23cc1d7e8" />
<img width="499" height="924" alt="image" src="https://github.com/user-attachments/assets/318ecf2f-4a89-46cb-9ada-31a8a93e25a8" />


# Analyse du manifeste — owasp.mstg.uncrackable3

## Manifeste brut (extrait via Drozer)

```xml
<manifest versionCode="1"
          versionName="1.0"
          compileSdkVersion="28"
          package="owasp.mstg.uncrackable3"
          platformBuildVersionCode="28"
          platformBuildVersionName="9">
  <uses-sdk minSdkVersion="19" targetSdkVersion="28" />
  <application
      allowBackup="true"
      supportsRtl="true"
      appComponentFactory="android.support.v4.app.CoreComponentFactory">
    <activity name="sg.vantagepoint.uncrackable3.MainActivity">
      <intent-filter>
        <action name="android.intent.action.MAIN" />
        <category name="android.intent.category.LAUNCHER" />
      </intent-filter>
    </activity>
  </application>
</manifest>
```

## Points d'analyse

| Attribut | Valeur | Risque |
|---|---|---|
| minSdkVersion | 19 (Android 4.4) | Élevé — supporte des versions Android très anciennes et non maintenues |
| targetSdkVersion | 28 (Android 9) | Moyen — non à jour (API 34+ recommandée) |
| allowBackup | true | Élevé — sauvegarde ADB possible sans root |
| Permissions déclarées | Aucune | — |
| Permissions utilisées | Aucune | — |
| Composants exportés | MainActivity uniquement | Faible (LAUNCHER obligatoire) |

## Conclusion

L'attribut `allowBackup="true"` est la principale faiblesse détectée dans le manifeste.
Il permet à un attaquant ayant accès physique ou ADB d'extraire les données de l'application
sans nécessiter de privilèges root via la commande :

    adb backup -f backup.ab owasp.mstg.uncrackable3
