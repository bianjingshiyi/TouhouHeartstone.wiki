# 默认规则事件表
这个页面收录了默认规则中所包含的所有事件。一个事件代表着一件发生在游戏中的行为，当游戏中的行为发生的时候，与之对应的事件便会产生。一个事件包含了与行动相关的信息，以及行动内容触发的子事件以及与之相关联的行为的事件。注意，这个页面所收录的事件是与规则相关的事件，也就是说发生在比规则更高层或者更底层的事件并不会收录在这个页面中。
## onInit
onInit事件发生在游戏初始化（Init）事件之后，代表了游戏规则对游戏初始化的相关处理，其内容包括决定初始玩家以及从牌库中抽一定数量的牌到初始手牌当中。该事件对所有玩家可见。包含子事件：
### initPlayerOrder
initPlayerOrder事件是onInit事件的子事件，代表了规则中在游戏初始化的时候随机排列玩家的行动顺序的行为。该事件对所有玩家可见。包含变量：
* orderedPlayers_index：类型为int[]，表示随机决定的按照行动顺序排序的玩家索引。该变量对所有玩家可见。
### initDraw
initDraw事件是onInit事件的子事件，代表了规则中在游戏初始化的时候每个玩家抽初始卡牌的行为。该事件对所有玩家可见。包含变量：
* player_index：类型为int，表示事件中抽初始卡牌的玩家。该变量对所有玩家可见。
* count：类型为int，表示事件中所抽的初始卡牌的数量。该变量对所有玩家可见。‘’
* drawedCards：类型为Card[]，表示事件中所抽的卡牌的数量。 
## onStart
onStart事件发生在所有玩家替换完初始手牌之后，代表着对战开始。对所有玩家可见。
## onTurnStart
onTurnStart事件发生在对战开始或另外一个玩家结束回合之后，代表着一个玩家的行动回合开始。对所有玩家可见。
* player_index：类型为int，表示是哪个玩家的回合开始。
## onPlayerPropertyChange
onPlayerPropertyChange事件发生在玩家属性发生改变的时候，比如玩家的水晶数量发生改变。通常对所有玩家可见，具体取决于游戏规则。包含变量：、
* players_index：类型为int[]，代表属性发生改变的玩家索引。
* propName：类型为string，代表发生改变的属性的名字。
* changeType：类型为PropertyChangeType，代表属性改变的类型。
* value：类型为object，代表改变后的属性的值。 
## onDraw
onDraw事件发生在玩家抽卡的时候，代表着玩家抽卡。对所有玩家可见。包含变量：
* player_index：类型为int，表示事件中抽卡的玩家。
* count：类型为int，表示要抽的卡片的数量。
* drawedCard：类型为Card[]，表示实际被抽的卡片。只对玩家自身可见。
## onCardPropertyChange
onCardPropertyChange事件发生在卡片属性发生改变的时候，比如卡片的生命值发生变化。可见性取决于规则。包含变量：
* cards：类型为Card[]，表示事件中属性发生改变的卡片。
* propName：类型为sting，代表发生改变的属性的名字。
* changeType：类型为PropertyChangeType，代表属性改变的类型。
* value：类型为object，代表改变后的属性的值。
## onUse
onUse事件发生在玩家使用卡片的时候。对所有玩家可见。包含变量：
* player_index：类型为int，代表事件中使用卡片的玩家索引。
* card：类型为Card，代表事件中所使用的卡片。
* position：类型为int，代表如果事件中使用的是随从卡，随从放置在战场上的位置。
* target：类型为Card，代表事件中使用的卡片的目标（如果有的话）。
## onAttack
onAttack事件发生在玩家命令卡片攻击的时候。对所有玩家可见。包含变量：
* card：类型为Card，代表事件中进行攻击的卡片。
* target：类型为Card，代表事件中进攻的目标。
## onChoose
onChoose事件发生在玩家选择一张卡的时候。对所有玩家可见。包含变量：
* player_index：类型为int，代表事件中进行选择的玩家索引。
* index：类型为int，代表事件中玩家选择的卡片索引。
## onSelectHand
onSelectHand事件发生在玩家选择手牌。对所有玩家可见。包含变量：
* player_index：类型为int，代表事件中进行弃牌的玩家索引。
* cards：类型为Card[]，代表事件中被弃掉的卡片。