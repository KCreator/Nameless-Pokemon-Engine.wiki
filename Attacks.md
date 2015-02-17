Temp:

This will teach you the basic format of pokemon moves:

Name - the moves name    
PP - The moves PP    
Base Power - The moves attack damage    
Accuracy - The moves accuracy    
Type - The moves type as an index    
Physical/Special/Status split - 1 = physical (attack v defense), 2 is special (special atk v special def ), 3 is "status" (No damage)    
effect - Hardcoded move effect (Unused)    

Move script - Explained below    

//Types:
TYPE_NORMAL 1    
TYPE_GROUND 2    
TYPE_STEEL 3    
TYPE_GRASS 4    
TYPE_DRAGON 5    
TYPE_FIGHT 6    
TYPE_ROCK 7    
TYPE_QMARKS 8    
TYPE_ELECTRIC 9    
TYPE_DARK 10    
TYPE_FLYING 11    
TYPE_BUG 12    
TYPE_FIRE 13    
TYPE_PHYCHIC 14    
TYPE_POISON 15    
TYPE_GHOST 16    
TYPE_WATER 17    
TYPE_ICE 18    
TYPE_FAIRY 19    

Move scripts: A script with commands to manipulate the battle scene!
Commands:
Emit //Particle effects:
--Emitter type, Particle image ,arguments for emitter type
--Emitter types:
---BURST_OTHER = Burst emitter: Arguments <count,XOfs,YOfs,Xspeed,Yspeed,Xvariance,YVariance,startsize,endsize,Life>

DoDamage //Does damage based on base power, stats and effectiveness

Will add more commands as needed

e.g.:
Tackle     
35     
50    
100    
1    
1    
0    
Emit BURST_OTHER Glow,20,0,0,0,0,0.01,0.01,0,1,1;
DoDamage;