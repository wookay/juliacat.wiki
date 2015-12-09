# 준비

 * mecab-ko-dic

    `` brew install mecab-ko-dic ``
    

# MeCab.jl 빌드

    julia> Pkg.clone("git@github.com:juliakorea/MeCab.jl.git")
    INFO: Cloning MeCab from git@github.com:juliakorea/MeCab.jl.git
    INFO: Computing changes...
    INFO: No packages to install, update or remove

    julia> using MeCab

    julia> mecab = Mecab("-d /usr/local/Cellar/mecab-ko-dic/1.6.1-20140814")
    MeCab.Mecab(Ptr{Void} @0x00007facc5a94490)
    
    julia> results = parse(mecab, "밥은 먹고 다니냐")
    6-element Array{MeCab.MecabNode,1}:
     MeCab.MecabNode("밥","NNG,*,T,밥,*,*,*,*,*")
     MeCab.MecabNode("은","JX,*,T,은,*,*,*,*,*")
     MeCab.MecabNode("먹","VV,*,T,먹,*,*,*,*,*")
     MeCab.MecabNode("고","EC,*,F,고,*,*,*,*,*")
     MeCab.MecabNode("다니","VV,*,F,다니,*,*,*,*,*")
     MeCab.MecabNode("냐","EC,*,F,냐,*,*,*,*,*")

    julia> for result in results
             println(result.surface, ":", result.feature)
           end
    밥:NNG,*,T,밥,*,*,*,*,*
    은:JX,*,T,은,*,*,*,*,*
    먹:VV,*,T,먹,*,*,*,*,*
    고:EC,*,F,고,*,*,*,*,*
    다니:VV,*,F,다니,*,*,*,*,*
    냐:EC,*,F,냐,*,*,*,*,*