Game.Objects["Wizard tower"].minigame.magicPS // MAGIC PER SECOND eg. (+0.02/s)
Game.Objects["Wizard tower"].minigame.magic // MAGIC


let magicEditingHacks={
    init:()=>{
        Game.Objects["Wizard tower"].minigame.magicPS =0// MAGIC PER SECOND eg. (+0.02/s)
        Game.registerHook('logic',magicEditingHacks.addCodeToLogicFunction)
                Game.registerHook('draw',magicEditingHacks.addCodeToDrawFunction)

    },
    mps:0,
    setMagic:(number)=> {
        Game.Objects["Wizard tower"].minigame.magic =number// MAGIC

    },
    setMagicPerSecond:(mps) =>{
        magicEditingHacks.mps=mps
    },
    addCodeToLogicFunction(){
Game.Objects["Wizard tower"].minigame.magic = Game.Objects["Wizard tower"].minigame.magic-Game.Objects["Wizard tower"].minigame.magicPS
Game.Objects["Wizard tower"].minigame.magic =Game.Objects["Wizard tower"].minigame.magic+(magicEditingHacks.mps/Game.fps)
    },
    addCodeToDrawFunction(){
        			Game.Objects["Wizard tower"].minigame.magicBarTextL.innerHTML=Math.min(Math.floor(Game.Objects["Wizard tower"].minigame.magicM),Beautify(Game.Objects["Wizard tower"].minigame.magic))+'/'+Beautify(Math.floor(Game.Objects["Wizard tower"].minigame.magicM))+(Game.Objects["Wizard tower"].minigame.magic<Game.Objects["Wizard tower"].minigame.magicM?(' ('+loc("+%1/s",Beautify(Math.max((magicEditingHacks.mps/Game.fps||0)*Game.fps,0.00),2))+')'):'');


    }
}
Game.registerMod("MAGIC REGENERATION STOPPER",magicEditingHacks)

function setCurrentMagic(number){
    magicEditingHacks.setMagic(number)
}function setMagic(number){
    magicEditingHacks.setMagic(number)
}
function setMagicPerSecond(mps) {
    magicEditingHacks.setMagicPerSecond(mps) // in decimals?
}
