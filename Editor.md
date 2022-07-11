## About:
`Editor` is one of two namespaces in which tools that serve no purpose in builds reside. The other is 'Optimization'. 'Editor' is used to contain tools that assist in debugging, or in the alteration of scenes and inspector entries. 

## Classes:

<b>[BetterDebug](https://github.com/HunAndBun/ArrowUtilities/wiki/(Class)-BetterDebug)</b> - a class that facilitates "clumping" of Debug.Log messages into a more user-friendly group.

## Notes: 

1. Despite the name Editor being used, these classes are not excluded in final builds in the fashion that a Unity Editor folder might be. This should be taken into consideration in the build-phase of your game. It may help to remove code from this namespace prior to builds, or wrap the code in `#If UNITY_EDITOR`.
2. The [About](#about) section of this entry may seem misleading, as only one tool is presently available under this namespace. It should be noted that these descriptions serve as both a rundown of the current functionality, and a hint as to where new tools should be implemented.