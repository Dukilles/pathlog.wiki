```Lua
-----------------------------------
-- Area: Ilrusi Atoll (Searat Salvation)
--  NPC: Giant Orobon
-----------------------------------
local ID = require("scripts/zones/Ilrusi_Atoll/IDs")
require("scripts/zones/Ilrusi_Atoll/globals/Orobon_Patrol")
require("scripts/globals/pathfind")
-----------------------------------

function onSpawn(npc)
    npc:initNpcAi()
    npc:setLocalVar("leg", 1)
    onPath(npc)
end

function onPath(npc)
    local npcID = npc:getID()
    local orobonOffset = 17002569
    local orobonNumber = npcID - orobonOffset
    local leg = npc:getLocalVar("leg")
    local legStart = dsp.path.first(orobon.patrol[orobonNumber][leg])
    local legEnd = dsp.path.last(orobon.patrol[orobonNumber][leg])

    if not npc:isFollowingPath() and npc:getLocalVar("runTimer") < os.time() then
        if npc:atPoint(legStart) then
            npc:pathThrough(dsp.path.fromStart(orobon.patrol[orobonNumber][leg]), dsp.pathflag.RUN)
        elseif npc:atPoint(legEnd) then
            npc:setLocalVar("runTimer", os.time() + 6)

            if leg < #orobon.patrol[orobonNumber] then
                npc:setLocalVar("leg", npc:getLocalVar("leg") + 1)
            elseif leg == #orobon.patrol[orobonNumber] then
                npc:setLocalVar("leg", 1)
            end
        end
    end
end

function onTrigger(npc)
    player:messageSpecial(ID.text.GLURP)
end
```