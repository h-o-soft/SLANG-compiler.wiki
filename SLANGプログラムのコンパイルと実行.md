# コンパイル

SLANGコンパイラは、SLANGのソースコードを、Z80のアセンブラソースにコンパイルします。

[インストール](https://github.com/h-o-soft/SLANG-compiler/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)のページを参考にインストール後、SLANGコンパイラ(通常はリリースバイナリのbinフォルダに入っている実行ファイル)を任意のパスにコピーし、

```
SLANGCompiler (ソースファイル名）
```

とする事で、エラーが発生しなければ、ソースファイル名の拡張子を「ASM」としたアセンブラソースが出力されます。

# ビルドとエミュレータでの実行

通常、SLANGソースをアセンブラソースにした後、下記の事を行う事が多いと思います。

1. アセンブラソースをアセンブルしてバイナリを出力
2. 出力したバイナリをエミュレータのディスクイメージにコピー
3. エミュレータでそのディスクイメージを読み込む
4. 起動後、そのバイナリを実行

SLANGコンパイラには、コンパイル、及び上記をまとめて行うビルドバッチ「slbuild.bat」(Mac/Linuxではビルドスクリプト「slbuild.sh」)が含まれています。

環境構築後、構築したフォルダにて、

```
slbuild (SLANGソースファイル) (環境名)
```

と、する事で、SLANGソースがコンパイル、アセンブルされ、ディスクイメージに書き込まれ、エミュレータを起動し、そのエミュレータが自動でプログラムの実行までを行います。

examples/FMANDEL.SL というSLANGプログラムをコンパイル、実行する場合は下記のようになります。

(LSX-Dodgersで実行)
```
slbuild examples/FMANDEL.SL lsx
```

(S-OSで実行)
```
slbuild examples/FMANDEL.SL sos
```

エミュレータのパスは各自異なると思いますので、slbuild.bat(.sh)の下記の部分を、自分の環境に従い書き換えてから実行してください。

(bat)
```
SET EMULATOR=C:\emu\x1\x1.exe
SET MSXEMULATOR=C:\emu\MSX\openmsx.exe
```

(sh)
```
EMUPATH=`readlink -f ~/emulator/x1/x1.exe`
MSXEMUPATH=`readlink -f /Applications/openMSX.app/Contents/MacOS/openmsx`

EMULATOR="wine $EMUPATH"
MSXEMULATOR="$MSXEMUPATH"
```

また、各種ツールのパスもビルドバッチ(スクリプト)内で設定していますので、必要に応じてそちらも書き換えてお使いください。

