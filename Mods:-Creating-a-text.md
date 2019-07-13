Go to your mod and click the texts button to list texts. Click insert to add a new text and edit it. This brings up the text editor. Here's what all the settings mean:

### Text
This is the text that will be output. For these examples, I'll use the text **"%S throws a punch at %T's %Tbsize %breasts!"**
You probably noticed the % signs. These are there to mark synonyms. The most common ones are by far %S and %T. Which stands for Sender and Target. These are replaced by the sender and target's names. Most texts are tied to an action (ability/spell) in which case the sender is the player that used the action, and target is the target of the action. You can scroll down in the editor to see all the synonyms you can use.

Underneath the text input is a preview of what your text might look like when run in game. You'll notice %T and %S being coloured.

### Nr players
This is how many players this text is meant for. In most cases you'll want to use 1. But for actions with multiple targets you can enter the nr of players you want to target here. You can use %T2 %T3 etc to target the other players. The only issue is you don't know which player is one and which player is two. But all conditions are run on each player by default. Writing multi-target texts is difficult, so I suggest starting off with single target.

### Conditions
Conditions are what ties the text to the game. Underneath the conditions field is a "collections" area. You can use these to add some of the most common conditions. HumOnHum for an instance says "this text should trigger when an action is used, it was successful, and both the attacker and target are humanoids". In the example case, we'll use HumOnHum to add those conditions, plus three extra: action_stdAttack, targetBreasts, targetUpperBodyNotHard. Here's an explanation for each of the conditions now tied to the text:

* targetNotBeast: Target of the action is not a beast, they are a humanoid.
* actionHit: The action used was successful (not a miss).
* senderNotBeast: The player who used the action is not a beast, they are a humanoid.
* eventIsActionUsed: This text should trigger when an action is used.
* action_stdAttack: The used action (the action that should trigger this text) was "attack" AKA stdAttack. It's very important to have an action_* condition. All action conditions start with "action_" so simply type that in and the editor will suggest actions for you.
* targetBreasts: The target of the action has breasts.
* targetUpperBodyNotHard: UpperBody and LowerBody refer to the item slots UpperBody and LowerBody. In this case the condition states the LowerBody armor must not be hard (like plate armor).

