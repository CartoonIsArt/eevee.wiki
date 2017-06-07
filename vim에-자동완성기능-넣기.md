# 자 동 완 성 !

![autocomplete](https://cia.kw.ac.kr/media/87315bf0-564e-4a4d-ab1e-77342fb7b71b.gif)  
vim에 자동완성 플러그인을 설치할 것이다.  
그런데 vim은 플러그인을 관리, 설치하는 기능을 제공하지 않는다.  

그렇다면?  

플러그인을 설치할 수 있게 해주는 스크립트로 플러그인을 관리하는 플러그인을 설치한 뒤 자동완성 플러그인을 설치하면 되는 것이다.   
_so cool~☆ 우.와.정.말.간.단.하.다!_

## Vundle 다운로드  
Vundle은 vim에서 플러그인을 쉽게 설치할 수 있게 해주는 플러그인이다.  

    $ git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim

## YouCompleteMe 다운로드  
YCM(YouCompleteMe)는 vim에서 자동완성을 가능하게 해주는 플러그인이다.  

    $ sudo apt install build-essential cmake python-dev python3-dev -y 
    $ git clone https://github.com/Valloric/YouCompleteMe.git ~/.vim/bundle/YouCompleteMe
    $ cd ~/.vim/bundle/YouCompleteMe
    $ git submodule update --init --recursive
    $ ./install.py --tern-completer

## 설☆치  
`~/.vimrc`파일 맨 끝에 아래 내용을 추가한다.  

set nocompatible              
filetype off                 
set rtp+=~/.vim/bundle/Vundle.vim  
call vundle#begin()  

Plugin 'VundleVim/Vundle.vim'  
Plugin 'Valloric/YouCompleteMe'  

call vundle#end()           
filetype plugin indent on    

vim에디터에서 `:VundleInstall`을 입력하여 설치완료한다.  
이제 당신은 vim에서도 자동완성으로 쾌-적한 개발을 할 수 있는 리눅스 초고수!☆