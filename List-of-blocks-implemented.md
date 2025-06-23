- [x] = Implemented
- [ ] = Not implemented yet
- = Not fully implemented

## Motion

- [x] `motion_movesteps`
- [x] `motion_turnright`
- [x] `motion_turnleft`
- [x] `motion_goto`
- [x] `motion_goto_menu`
- [x] `motion_gotoxy`
- `motion_glideto` (moves instantly)
- [x] `motion_glideto_menu`
- `motion_glidesecstoxy` (moves instantly)
- [x] `motion_pointindirection`
- [x] `motion_pointtowards`
- [x] `motion_pointtowards_menu`
- [x] `motion_changexby`
- [x] `motion_setx`
- [x] `motion_changeyby`
- [x] `motion_sety`
- [x] `motion_ifonedgebounce`
- [ ] `motion_setrotationstyle` (rotation style isnt implemented yet)
- [x] `motion_xposition`
- [x] `motion_yposition`
- [x] `motion_direction`

## Looks

- `looks_sayforsecs`
- `looks_say`
- `looks_thinkforsecs`
- `looks_think`
- [x] `looks_switchcostumeto`
- [x] `looks_costume`
- `looks_nextcostume`
- [ ] `looks_switchbackdropto`
- [ ] `looks_backdrops`
- [ ] `looks_nextbackdrop`
- [x] `looks_changesizeby`
- [x] `looks_setsizeto`
- [ ] `looks_changeeffectby` (effects are probably going to be implemented last because of technical difficulty)
- [ ] `looks_seteffectto`
- [ ] `looks_cleargraphiceffects`
- [x] `looks_show`
- [x] `looks_hide`
- [x] `looks_gotofrontback`
- [x] `looks_goforwardbackwardlayers`
- [x] `looks_costumenumbername`
- [x] `looks_backdropnumbername`
- [x] `looks_size`

## Sound

- `sound_playuntildone` (works as `sound_play`)
- [x] `sound_sounds_menu`
- [x] `sound_play`
- [ ] `sound_stopallsounds`
- [ ] `sound_changeeffectby`
- [ ] `sound_seteffectto`
- [ ] `sound_cleareffects`
- [ ] `sound_changevolumeby`
- [x] `sound_setvolumeto`
- [x] `sound_volume`

## Events

- [x] `event_whenflagclicked`
- [x] `event_whenkeypressed`
- [ ] `event_whenthisspriteclicked`
- [ ] `event_whenstageclicked`
- [ ] `event_whenbackdropswitchesto`
- [ ] `event_whengreaterthan`
- [x] `event_whenbroadcastreceived`
- [x] `event_broadcast`
- `event_broadcastandwait` (works as `event_broadcast`)

## Control

- [x] `control_wait`
- [x] `control_repeat`
- [x] `control_forever`
- [x] `control_if`
- [x] `control_if_else`
- [ ] `control_wait_until`
- [ ] `control_repeat_until`
- [ ] `control_while`
- [ ] `control_stop`
- [x] `control_start_as_clone`
- [x] `control_create_clone_of`
- [x] `control_create_clone_of_menu`
- [x] `control_delete_this_clone`

## Sensing

- [x] `sensing_touchingobject`
- [x] `sensing_touchingobjectmenu`
- `sensing_touchingcolor`
- [ ] `sensing_coloristouchingcolor`
- [ ] `sensing_distanceto`
- [ ] `sensing_distancetomenu`
- [ ] `sensing_askandwait`
- [ ] `sensing_answer`
- [x] `sensing_keypressed`
- [x] `sensing_keyoptions`
- [x] `sensing_mousedown`
- [x] `sensing_mousex`
- [x] `sensing_mousey`
- [ ] `sensing_setdragmode`
- `sensing_loudness` (currently only returns `0`)
- [x] `sensing_timer`
- [x] `sensing_resettimer`
- [ ] `sensing_of`
- [ ] `sensing_of_object_menu`
- [x] `sensing_current`
- [x] `sensing_dayssince2000`
- `sensing_username` (currently only returns `USERNAME`)

## Operators

- [x] `operator_add`
- [x] `operator_subtract`
- [x] `operator_multiply`
- [x] `operator_divide`
- `operator_random` (not integer, only floating numbers)
- [x] `operator_gt`
- [x] `operator_lt`
- [x] `operator_equals`
- [x] `operator_and`
- [x] `operator_or`
- [x] `operator_not`
- [x] `operator_join`
- [x] `operator_letter_of`
- [x] `operator_length`
- [ ] `operator_contains`
- [ ] `operator_mod`
- [ ] `operator_round`
- [ ] `operator_mathop`

## Variables + Lists

- [x] `data_variable`
- [x] `data_setvariableto`
- [ ] `data_changevariableby`
- [ ] `data_showvariable`
- [ ] `data_hidevariable`
- [ ] `data_listcontents`
- [ ] `data_addtolist`
- [ ] `data_deleteoflist`
- [ ] `data_deletealloflist`
- [ ] `data_insertatlist`
- [ ] `data_replaceitemoflist`
- [ ] `data_itemoflist`
- [ ] `data_itemnumoflist`
- [ ] `data_lengthoflist`
- [ ] `data_listcontainsitem`
- [ ] `data_showlist`
- [ ] `data_hidelist`

## My Blocks

- [ ] `procedures_definition`
- [ ] `procedures_prototype`
- [ ] `procedures_call`
- [ ] `argument_reporter_string_number`
- [ ] `argument_reporter_boolean`

---

72/137 Implemented in total