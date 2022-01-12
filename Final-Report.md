由於Nand2tetris課程裡面使用CPU的是HackCPU,有一些速度上的缺陷,需要一些方法讓CPU的運算速度變快,所以為了解決問題衍生出以下主題:
## 讓電腦變快的方法
* 加入乘法和除法的硬體電路

* 加入浮點數運算的硬體電路  
  
* 使用前瞻加法器取代鏈波進位加法器
```
邏輯閘運算時會有延遲時間，所以在一個電路中的經過的邏輯閘越多，運算的延遲時間越長，
相對的，前瞻加法器經過的邏輯閘較少，故他的運算時間會比漣波加法器來的更加的少。
```
* 加入現代CPU使用的一些加速技巧
```
1.多層次快取
2.管線(pipeline)機制
3.多核心 + Hyper-Threading
4.螢幕繪圖交給顯卡上的 GPU...等等
```
## RISC-V
* 電腦的運算核心，靠著解讀與執行指令(instruction) 來維持電腦的運作。
* CPU 的指令集可簡單分為2種：RISC（reduced instruction set computer, 精簡指令集電腦）和 CISC（Complex Instruction Set Computer, 複雜指令集電腦）    
RISC-V、MIPS、Arm 架構屬於 RISC，x86 屬於CISC。RISC 指令集中的指令數量不多，功能也不多，所以需要較多指令才能相同的工作；CISC 則相反，他指令數量超多，功能超多，很多時候只要一行指令就可以完成需要的功能。詳細比較如下：  
![](https://cdn.discordapp.com/attachments/929086423397707846/930945706095681617/unknown.png)
* 在晶片市場RISC-V與Arm及x86的差別如下:
![](https://cdn.discordapp.com/attachments/929086423397707846/930957407943811142/unknown.png)

## 學習心得
閱讀了老師的簡報及網路上的內容讓我了解更多關於電腦的一些觀念以及CPU處理速度上的問題,簡報裡有探討HackCPU在處理速度上的缺陷,發現可以透過加入一些有浮點數運算的硬體電路及使用前瞻加法器取代鏈波進位加法器來讓CPU的運算速度提升,從而讓電腦的處理速度變快。RISC-V雖然在性能方面沒有x86來得強大,但是RISC-V架構簡單,因此面積小且功耗低起且容易取得資源,不像x86受制於所屬公司知識產權的控制,因此不需授權費用,成本較低。在彈性方面,RISC-V預留了客製指令的擴充空間,可以根據不同需求做出相對應設計。這點在x86和Arm處理器中幾乎做不到,使得RISC-V在半導體產業上能逐漸與Arm及x86抗衡。
## 參考資料:
https://www.slideshare.net/ccckmit/ss-85466673  
https://weikaiwei.com/riscv/riscv-1/  
https://www.edntaiwan.com/20181211nt31-analysis-the-wave-of-risc-v-processor/

