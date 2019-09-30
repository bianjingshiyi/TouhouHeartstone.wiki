要开始游戏，首先要新建Game对象，然后调用addPlayer(IFrontend frontend,int[] deck)来为游戏添加玩家，前一个参数是该玩家前端的抽象，后一个参数是这个玩家使用的卡组，长度为31，第一张卡的ID是玩家所使用的角色卡的ID，后30个ID是卡组中每一张卡的ID。

调用Game.init方法开始游戏。此时会收到Witness（onInit），包含内容：
1. deck(int[]):玩家的初始卡组，注意这里的卡组中不包括被玩家初始抽走的卡
2. masterCardsDID(int[]):每一个玩家所使用的角色卡的DefineID
2. masterCardsRID(int[]):每一个玩家所使用的角色卡的RuntimeID
3. sortedPlayersIndex(int[]):按照行动顺序排序的玩家索引
4. initCardsDID(int[]):每个玩家都会收到自己的初始卡牌的DID，但是不会收到其他的玩家的
5. initCardsRID(int[][]):所有玩家的初始卡牌的RuntimeID

调用initReplace(int playerIndex,int[] cardsRID)来替换玩家的初始卡牌. 此时产生Witness(OnInitReplace)：
1. playerIndex(int):进行初始手牌替换的玩家索引
2. originCardsRID(int[]):被替换的卡牌的RID
2. replacedCardsRID(int[]):在替换之后，作为替换的卡片的RID，顺序与被替换的卡片参数的顺序相同
3. replacedCardsDID(int[]):只有玩家自己才能看到的，替换卡片的DID

当所有玩家都替换过初始手牌之后（不进行任何替换也算替换过）之后，游戏就会开始，收到onStart的Witness。onStart没有任何内容，是空的。在onStart之后，紧跟着onTurnStart事件：
1. playerIndex(int):回合开始的玩家索引
2. 子事件onMaxGemChange
3. 子事件onGemChange
4. 子事件onDraw

当玩家的最大水晶数发生变化的时候，会产生Witness(onMaxGemChange):
1.playerIndex(int)
2.value(int):数量发生改变后的最大水晶数

当玩家的水晶数发生变化的时候，会产生Witness(onGemChange):
1.playerIndex(int)
2.value(int):数量发生改变后的水晶数

玩家抽牌时，产生Witness(onDraw):
1. playerIndex(int):抽牌的玩家索引
2. cardRID(int):抽到的卡牌的RID
3. cardDID(int):只有自己能看到，抽到的卡牌的DID

当抽卡时，如果玩家的手牌大于等于10张（实际上应该不存在超过10张的情况），会触发爆牌机制，被抽到的牌不会进入手牌而是直接送入墓地。产生Witness(onBurn):
1. playerIndex(int):被爆牌的玩家索引
2. cardRID(int):被爆的卡牌的RID
3. cardDID(int):被爆的卡牌的DID

当抽卡时，如果玩家的牌库中没有牌，会触发疲劳机制，玩家会受到1点伤害，并且每次触发疲劳都会使下一次的伤害加1。产生Witness(onTired):
1. playerIndex(int):受到疲劳伤害的玩家
2. 子事件onDamage

调用use(int playerIndex,int cardRID,int targetPosition,int targetCardRID)来使用手牌中的卡牌，收到onUse的Witness：
1. playerIndex(int):使用卡片的玩家索引
2. cardRID(int):使用的卡片的RID
3. cardDID(int):使用的卡片的DID
4. targetPosition(int):使用卡片的目标位置，如果用的是法术这种没有目标位置的卡片，那么值为-1
5. targetCardRID(int):卡片使用的目标卡的RID，如果卡片没有目标，那么值为0

如果使用的是随从牌，那么会包含一个子事件onSummon:
1. playerIndex(int):召唤随从的玩家索引
2. cardRID(int):召唤的随从的RID
3. cardDID(int):召唤的随从的DID
4. position(int):召唤随从所在的位置（0~6）

调用attack(int playerIndex,int cardRID,int targetCardRID)来命令场上的随从攻击，收到onAttack的Witness：
1. playerIndex(int):进行攻击的玩家索引
2. cardRID(int):进行攻击的随从的RID
3. targetCardRID(int):攻击的目标卡片的RID
包含子事件onDamage:
1. cardsRID(int[]):受到伤害的卡片的RID，一个伤害事件中可能包含多张卡片同时受到伤害。
2. amounts(int[]):每张卡受到的对应伤害。
如果有任何随从的生命值或者最大生命值小于等于0，那么onDamage事件还会包含子事件onDeath:
1. cardsRID(int[]):挂掉的卡片的RID，一个死亡事件中可能包含多张卡片同时死亡。
如果死亡的是玩家的MasterCard，那么还会包含子事件onGameEnd：
1. winnerPlayersIndex(int):获胜玩家们，如果数组长度为0，说明是平局没有任何人获胜。

调用turnEnd(int playerIndex)来让玩家结束当前回合：
1. playerIndex(int):结束回合的玩家
在onTurnEnd事件之后会紧跟着onTurnStart事件。