# サクラエディタ
サクラエディタはMS Windows上で動作する日本語テキストエディタです。

公式サイト: https://sakura-editor.github.io/

## マクロ
* 指定した文字を含まない行を削除
    ``` js
    // 指定した文字を含まない行を削除(正規表現で削除しているため正規表現記号は\を付ける必要あり)
    function deleteLineNotContainSelectedStr() {
        var targetStr = InputBox( "絞りたい行に含まれる文字列を入力して下さい。", "", 0 );
        Editor.ReplaceAll("^(?!.*("+targetStr +")).*$(\\r\\n|)", "", 0x004);
        Editor.ReDraw(0);
    }
    deleteLineNotContainSelectedStr();
    ```

* 複数の命名規則に変換
    ``` js
    // 空白区切りの文字列を様々な記法に変換
    main();

    function main() {
        var str = Editor.GetLineStr(0).replace("\r\n", "");

        var strUpperSnake = str.replace(/ +/g, "_").toUpperCase();
        var strLowerSnake = str.replace(/ +/g, "_").toLowerCase();
        var strLowerChain = str.replace(/ +/g, "-").toLowerCase();

        var strUpperCamel = "";
        var splitStr = strUpperSnake.split("_");
        for (var i = 0; i < splitStr.length; i++) 
        {
            if (splitStr[i] != "" && splitStr[i] != null && typeof splitStr[i] !== "undefined") 
            {
                var head = splitStr[i].substring(0, 1).toUpperCase();
                var inner = splitStr[i].substring(1).toLowerCase();
                //var inner = splitStr[i].substring(1, (splitStr[i].length)).toLowerCase();
                strUpperCamel += head + inner;
            }
        }
        
        var strLowerCamel = strUpperCamel.substring(0, 1).toLowerCase() + strUpperCamel.substring(1);

        var strResult = "\r\n";
        strResult     += strUpperCamel + "\r\n";
        strResult     += strLowerCamel + "\r\n";
        strResult     += strUpperSnake + "\r\n";
        strResult     += strLowerSnake + "\r\n";
        strResult     += strLowerChain + "\r\n";
        Editor.InsText(strResult);
    }
    ```