# Git

## SSHキー接続

‘’’
rem SSHフォルダ作成
If not exist %USERPROFILE%\.ssh mkdir %USERPROFILE%\.ssh

rem SSHキー作成
C:\Windows\System32\OpenSSH\ssh-keygen -t rsa

rem %USERPROFILE%\.ssh\id_rsa.pub`の内容をgithubに登録
pause

rem configファイル作成
echo Host github> config
echo     User git>> config
echo     Hostname github.com>> config
echo     IdentityFile ~/.ssh/id_rsa>> config

rem SSH接続host追加 ※yesと入力
C:\Windows\System32\OpenSSH\ssh git@github.com
‘’’