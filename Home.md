# プログラムのダウンロード
- githubの画面にて「code」のタブをクリックし、「programs」をクリックします。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Download/ReadMePic01_1.png)  
  
  
- 「Ptosh-csv.R」をクリックします。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Download/ReadMePic02_1.png)  
  
  
- 「RAW」をクリックします。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Download/ReadMePic03_1.png)  
  
  
- 「Ctrl」キーと「A」キーを同時に押して全選択状態にし、「Ctrl」キーと「C」キーを同時に押してコピーして下さい。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Download/ReadMePic04_1.png)  
  
  
- メモ帳などのテキストエディタを開いて、コピーした情報を貼り付け、デスクトップなど、任意の場所に保存して下さい。  
ファイル名は「Ptosh-csv.R」とつけて下さい。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Download/ReadMePic05_1.PNG)  
  
# プログラムの実行
- 変換する元のCSVファイルを格納します。  
作業用のフォルダを決めたら、そのフォルダの下に「rawdata」「output」という名前のフォルダを作成して下さい。  
![exce_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic00_1.png)  
「rawdata」の中に、CSVファイルを入れて下さい。団体名で始まるもの、試験名で始まるものすべて同じフォルダに格納します。  
![exce_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic00_2.png)  
  
  
- Rを起動して下さい。  
![exce_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic01_1.png)  
  
  
- ファイル→スクリプトを開くを選択し、「Ptosh-csv.R」を開いて下さい。  
![exec_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic02_1.png)  
  
  
- 「Ptosh-csv.R」がRエディタで開きます。  
2行目の"JPLSG"、3行目の"ALL-B12"を、変換対象の団体名、試験名に修正して下さい。  
7行目の"//aronas〜"を、先ほどrawdataのフォルダを作成した場所のフォルダパスに変更して下さい。  
![exec_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic03_1.png)  
  
  
- 「Ctrl」キーと「A」キーを同時に押して全選択状態にし、右クリックで出る「カーソル行または選択中のRコードを実行」を選択して下さい。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic04_1.png)  
  
  
- 処理が実行されます。Rコンソールの最後の行に「＞」が表示されたら処理終了です。エラーが出た場合はお手数ですがご連絡下さい。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic05_1.png)  
  
  
- 「output」フォルダに変換後のファイルが格納されます。  
「rawdata」フォルダに、変換する前のファイル、変換対象外のファイルが残りますので、必要に応じてご確認下さい。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic06_1.png)  
  
