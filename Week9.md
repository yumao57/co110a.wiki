# Memory
```
CHIP Memory {
    IN in[16], load, address[15];
    OUT out[16];

    PARTS:
    // Put your code here:
    //0x6000=11000000000(in binary/16bits) for Keyboard
    //0x4000-0x5FFF=>10000000000-101111111111111(in binary/16bits) for screen memory

    Not(in=address[14],out=isram);
    And(a=isram,b=load,out=raml);

    Or(a=isram,b=address[13],out=isscr1);
    Not(in=isscr1,out=isscr2);
    And(a=isscr2,b=load,out=scrl);

    RAM16K(in=in,load=raml,address=address[0..13],out=rout);
    Screen(in=in,load=scrl,address=address[0..12],out=sout);
    Keyboard(out=kout);

    Mux16(a=sout,b=kout,sel=address[13],out=precho);
    Mux16(a=rout,b=precho,sel=address[14],out=out);
}
```
# Computer
```
CHIP Computer {

    IN reset;

    PARTS:
    // Put your code here:
    ROM32K(address=pc,out=ins);
    CPU(inM=nm,instruction=ins,reset=reset,writeM=rm,outM=om,addressM=addM,pc=pc);
    Memory(in=om,address=addM,load=rm,out=nm);
}
```