1. `build-exe`ブランチに変更する
    - `git checkout -b build-exe origin/build-exe`
1. 必要なライブラリを取得する
    - `pip install -r requirements.txt`
1. exeファイルを作成する
    1. console なし
        - `pyinstaller main.py --noconsole --onefile`
    1. console あり
        - `pyinstaller main.py --onefile`