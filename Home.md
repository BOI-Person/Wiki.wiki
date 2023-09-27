# Welcome to the **BOI-Person wiki**

- [Base](Base)
- [DSLib](DSLib)

![image](https://github.com/BOI-Person/Wiki/assets/145994627/d1233209-9bf2-450e-83a2-ffa9bfa1a1e5)

```mermaid

---
title: Build Flow
---

flowchart TD

    subgraph Build Use Case
        Xcode_ipa_Build_DepolyGate
        Xcode_ipa_Build_AppStore
        Unity_ipa_Build_DepolyGate
        Unity_ipa_Build_AppStore
        Unity_aab_Build_GooglePlay
    end
    subgraph Bash
        unity_ios_project_build
        unity_android_project_build

        ipa_build
        ipa_depoly_gate_upload
        ipa_store_check
        ipa_store_upload

        aab_store_check
        aab_store_upload

        subgraph Bash_Const
            sss
        end
        subgraph Unity
            Builder.IOSBuild
            Builder.AndroidBuild
            subgraph Unity_Const
                BuildVerison
                TeamID
                identifire 
            end
        end
    end

    

    unity_ios_project_build --> Builder.IOSBuild
    Builder.IOSBuild --> ipa_build
    
    Unity_ipa_Build_DepolyGate --> unity_ios_project_build
    Unity_ipa_Build_AppStore --> unity_ios_project_build
    Unity_aab_Build_GooglePlay--> unity_android_project_build

    unity_android_project_build --> Builder.AndroidBuild

    Builder.AndroidBuild --> aab_store_check
    Builder.AndroidBuild --> aab_store_upload

    Xcode_ipa_Build_DepolyGate --> ipa_build
    Xcode_ipa_Build_AppStore --> ipa_build

    ipa_build --> ipa_depoly_gate_upload
    ipa_build --> ipa_store_check
    ipa_build --> ipa_store_upload

%% ApplicationLoader亡き後の私たちはどうやってipaをアップロードするのか --> https://blog.nkzn.net/entry/2019/09/22/181836
```
