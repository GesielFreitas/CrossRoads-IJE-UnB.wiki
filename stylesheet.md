
# Stylesheet

    This document is the style guide of the crossRoads's project, developed for the discipline of digital games and improved for the discipline of programming techniques, both ministered in Universidade de Brasília.[Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) stylesheet was used as the base, and the needed adaptations were presented on this document.


## Declarations

### Class Name and Enums

Each initial letter of each word should be uppercase. In case of a compound name, the words should be together without underscore between them.  

##### Wrong

```C++
class game_object {

}
```

```C++
class button {

}
```

```C++
enum class audiostate {

}
```

##### Right
```C++
class GameObject {

}
```

```C++
class Button {

}
```

```C++
enum class AudioState {

}
```

### Functions and Variables

Variables and functions names should be lowercase with underscores between words.

##### Wrong

```C++
void MonsterAI::processPos() {
    ...
}
```
```C++
void MonsterAI::Process_pos() {
    ...
}
```

```C++
hasDamage = false;
```

```C++
hasdamage = false;
```

##### Right

```C++
void MonsterAI::process_pos() {
    ...
}
```

```C++
has_damage = false;
```

### Constants

 Constant names should be uppercase with underscores between words.

 ##### Wrong
 ```C++
 const int player_distance = 850;
 ```
 ```C++
 const int PlayerDistance = 850;
 ```
 ```C++
 const int Player_distance = 850;
 ```

 ##### Right

 ```C++
 const int PLAYER_DISTANCE = 850;
 ```

## Indentation

Use 4 spaces per indentation level.

##### Wrong

```C++
void Game::set_properties( std::string name, std::pair<int, int> window_size ) {

main_name = name;
main_window_size = window_size;

}
```

```C++
void Game::set_properties( std::string name, std::pair<int, int> window_size ) {

            main_name = name;
            main_window_size = window_size;

}
```

##### Right
```C++
void Game::set_properties(std::string name, std::pair<int, int> window_size) {

    main_name = name;
    main_window_size = window_size;

}
```

## Scope

### Braces

When start a new code block use braces for emulating pure blocks.The opening brace must appear on the same line of the structure who contains it, separated by 2 blank spaces after its end. The closing brace must appear on the line after the block end.

##### Wrong
```C++
bool Game::start_sdl()
{
    ...
}
```

```C++
bool Game::start_sdl() { ... }
```
##### Right

```C++
bool Game::start_sdl() {
    ...
}
```

### Code blocks

When starting a new code block, braces must be used to delimit it.

##### Wrong

```C++
if( start_sdl() && create_window() )
    Log::instance.info("Iniciando o jogo");
```

```C++
if( start_sdl() && create_window() ) Log::instance.info("Iniciando o jogo");
```

##### Right

```C++
if( start_sdl() && create_window() ) {
    Log::instance.info("Iniciando o jogo");
}
```

## Whitespaces

### Control Structures

If the content within the frame conditions is not empty, a whitespace should be added after opening the parenthesis and another before closing.

##### Wrong

```C++
if(life == 3) {
    ...
}
```

```C++
while(value < max ) {

}
```


##### Right

```C++
if( life == 3 ) {
    ...
}
```

```C++
while( value < max ) {

}
```

### Parenthesis

The opening of the parenthesis must be immediately after the sentence calling it not having.

##### Wrong

```C++
if ( life == 3 ) {
    ...
}
```

##### Right

```C++
if( life == 3 ) {
    ...
}
```

### Function Parameters

Parameters of functions should not contain spaces in relation to parenthesis. If there is more than one parameter, a whitespace should be included after each separating comma.

##### Wrong

```C++
m_monster_controler->play_animation("monster_walk",true);
```

```C++
m_monster_controler->play_animation( "monster_walk", true );
```

```C++
m_monster_controler->play_animation( "monster_damage" );
```

##### Right

```C++
m_monster_controler->play_animation("monster_walk", true);
```

```C++
m_monster_controler->play_animation("monster_damage");
```

### Operators

All the operators must be separated from the operands by a whitespace in both sides.

##### Wrong

```C++
if( life==3 ) {
    ...
}
```

```C++
move_time= Game::instance.timer->getTicks()+900;
```


##### Right

```C++
if( life == 3 ) {
    ...
}
```

```C++
move_time = Game::instance.timer->getTicks() + 900;
```
### Pointer Operators

The operator accessing a pointer must be adjacent to the referent variable, containing a whitespace before and not after the operator.

##### Wrong

```C++
GameObject * ground;
```
```C++
GameObject* ground;
```

```C++
Player(GameObject & main_game_object);
```

##### Right

```C++
GameObject *ground;
```

```C++
Player(GameObject &main_game_object);
```

### Dynamic cast

Dynamic cast should not have spaces inside the '<' and '>' operators and should contain a whitespace after the cast is closed.

##### Wrong

```C++
AudioComponent *boss_dash_audio = (dynamic_cast<AudioComponenti*>());
```

```C++
AudioComponent *boss_dash_audio = (dynamic_cast< AudioComponenti* > ());
```

```C++
AudioComponent *boss_dash_audio = (dynamic_cast<AudioComponenti *> ());
```
##### Right

```C++
AudioComponent *boss_dash_audio = (dynamic_cast<AudioComponenti*> ());
```
