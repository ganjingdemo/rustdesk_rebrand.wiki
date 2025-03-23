Reference build log in github: 
[logs_36082913922.zip](https://github.com/user-attachments/files/19408593/logs_36082913922.zip)

From the GitHub build log, vcpkg should update to https://github.com/microsoft/vcpkg.git, commit hash 1de2026f28ead93ff1773e6e680387643e914ea1

First run bootstrap-vcpkg.bat

In the log it use git bash to run.

shell: C:\Program Files\Git\bin\bash.EXE --noprofile --norc -e -o pipefail {0}

From build log:
vcpkg install --recurse --clean-after-build --x-install-root c:\vcpkg\install --triplet x64-windows-static