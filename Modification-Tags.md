## Comprehensive list of currently available modifier tags and value types:


<details>
<summary>OFFSET X</summary>
	
| TAG | TYPE |
|-|-|
| offset_x | REAL |
| offset_x_return_speed | REAL |
	
</details>

<details>
<summary>OFFSET Y</summary>
	
| TAG | TYPE |
|-|-|
| offset_y | REAL |
| offset_y_return_speed | REAL |
	
</details>

<details>
<summary>HARD STOP</summary>
	
| TAG | TYPE |
|-|-|
| hard_stop_frames | REAL |
| hard_stop_seconds | REAL |
	
</details>

<details>
<summary>REWIND</summary>
	
| TAG | TYPE |
|-|-|
| rewind | BOOL |
| rewind_speed | REAL |
	
</details>

<details>
<summary>FONT SWAP (_fontDrawEach must be set true in .initialise() to have spacing work properly)</summary>
	
| TAG | TYPE |
|-|-|
| font_swap | Asset.GMFont |
	
</details>

<details>
<summary>SCRIPT</summary>
	
| TAG | TYPE |
|-|-|
| script | FUNCTION |
| script_arg1 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_arg2 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_arg3 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_arg4 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_arg5 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_arg6 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_arg7 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_arg8 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_arg9 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_arg10 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_arg11 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_arg12 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_arg13 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_arg14 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_arg15 | STRING, BOOL, C_CONSTANTS, REAL, OR ASSET |
| script_repeat | BOOL |

	
</details>

<details>
<summary>ALPHA</summary>

| TAG | TYPE |
|-|-|
| alpha | REAL |
| |
| alpha_wave | BOOL |
| alpha_wave_frq | REAL |
| alpha_wave_amp | REAL |
| alpha_wave_sep | REAL |
| alpha_wave_fade_in  | BOOL |
| alpha_wave_fade_out | BOOL |
| alpha_wave_fade_frames | REAL |
| |
| alpha_random | BOOL |
| alpha_random_amount | REAL |
| alpha_random_fade_in | BOOL |
| alpha_random_fade_out | BOOL |
| alpha_random_fade_frames | REAL |
| |
| alpha_random_range | BOOL |
| alpha_random_amount_low  | REAL |
| alpha_random_amount_high | REAL |
| alpha_random_range_fade_in | BOOL |
| alpha_random_range_fade_out | BOOL |
| alpha_random_range_fade_frames | REAL |

</details>

<details>
<summary>COLOUR</summary>
	
| TAG | TYPE |
|-|-|
| colour  | HEX, C_CONSTANTS, OR REAL - Sets for all four colours | 
| colour1 | HEX, C_CONSTANTS, OR REAL |
| colour2 | HEX, C_CONSTANTS, OR REAL |
| colour3 | HEX, C_CONSTANTS, OR REAL |
| colour4 | HEX, C_CONSTANTS, OR REAL |

</details>

<details>
<summary>COLOUR - MERGE</summary>
	
| TAG | TYPE | RANGE |
|-|-|-|
| colour_merge  | BOOL | 
| colour_merge_1 | HEX, C_CONSTANTS,  OR REAL |
| colour_merge_2 | HEX, C_CONSTANTS,  OR REAL |
| colour_merge_amount | REAL | (0-1)|

</details>

<details>
<summary>COLOUR - RANDOM</summary>
  
| TAG | TYPE | RANGE |
|-|-|-|
| colour_random | BOOL |
| colour_random_red   | REAL | (0 - 255) |
| colour_random_green | REAL | (0 - 255) |
| colour_random_blue  | REAL | (0 - 255) |
| colour_random_fade_in | BOOL |
| colour_random_fade_out | BOOL |
| colour_random_fade_frames | REAL |

</details>

<details>
<summary>SCALE</summary>
  
| TAG | TYPE |
|-|-|
| scale   | REAL |
| scale_x | REAL |
| scale_y | REAL |

</details>

<details>
<summary>WAVE</summary>
  
| TAG | TYPE |
|-|-|
| wave | BOOL |
| wave_frq | REAL |
| wave_amp | REAL |
| wave_sep | REAL |
| wave_angle | REAL |
| wave_fade_in  | BOOL |
| wave_fade_out | BOOL |
| wave_fade_frames | REAL |

</details>

<details>
<summary>PULSATE</summary>
  
| TAG | TYPE |
|-|-|
| pulsate_x | BOOL |
| pulsate_y | BOOL |
| pulsate_frq | REAL |
| pulsate_amp | REAL |
| pulsate_sep | REAL |
| pulsate_fade_in  | BOOL |
| pulsate_fade_out | BOOL |
| pulsate_fade_frames | REAL |

</details>

<details>
<summary>SHAKE</summary>
  
| TAG | TYPE |
|-|-|
| shake_x | BOOL |
| shake_y | BOOL |
| shake_amount | REAL |
| shake_fade_in  | BOOL |
| shake_fade_out | BOOL |
| shake_fade_frames | REAL |

</details>

<details>
<summary>RAINBOW</summary>
  
| TAG | TYPE |
|-|-|
| rainbow | BOOL |
| rainbow_backward | BOOL |
| rainbow_speed | REAL |
| rainbow_fade_in | BOOL |
| rainbow_fade_out | BOOL |
| rainbow_fade_frames | REAL |

</details>

<details>
<summary>TYPEWRITER</summary>
  
| TAG | TYPE |
|-|-|
| typewriter | BOOL - Default is true. |

</details>

<details>
<summary>WRITE SPEED</summary>
  
| TAG | TYPE | DESC |
|-|-|-|
| write_speed | REAL | Characters per second |

</details>

<details>
<summary>WAIT</summary>
  
| TAG | TYPE | DESC |
|-|-|-|
| wait_frames | REAL | FRAME COUNT |
| wait_seconds | REAL | SECONDS |
</details>

<details>
<summary>ROTATION</summary>
  
| TAG | TYPE |
|-|-|
| rotation | BOOL |
| rotation_angle | REAL |
| rotation_speed | REAL |
| rotation_fade_in  | BOOL |
| rotation_fade_out | BOOL |
| rotation_fade_frames | REAL |
| |
| rotation_oscillate | BOOL |
| rotation_oscillate_angle | REAL |
| rotation_oscillate_frq | REAL |
| rotation_oscillate_amp | REAL |
| rotation_oscillate_sep | REAL |
| rotation_oscillate_fade_in  | BOOL |
| rotation_oscillate_fade_out | BOOL |
| rotation_oscillate_fade_frames | REAL |

</details>

<details>
<summary>DIRECTION</summary>
  
| TAG | TYPE |
|-|-|
| direction | BOOL |
| direction_angle | REAL |
| direction_curve_level | REAL |

</details>

<details>
<summary>SDF (SDF must be enabled in font asset, recommend max spread for best effect)</summary>
  
| TAG | TYPE |
|-|-|
| sdf | BOOL |
| sdf_thickness | REAL |

> `sdf` must be added to use other SDF tags.

</details>
<details>
<summary>SDF - CORE</summary>
  
| TAG | TYPE | RANGE |
|-|-|-|
| sdf_core_colour | HEX, C_CONSTANTS, OR REAL |
| sdf_core_colour_random | BOOL |
| sdf_core_colour_random_red | REAL | (0 - 255) |
| sdf_core_colour_random_green | REAL | (0 - 255) |
| sdf_core_colour_random_blue | REAL | (0 - 255) |
| |
| sdf_core_alpha | REAL |
| sdf_core_rainbow | BOOL |
| sdf_core_rainbow_speed | REAL |

</details>
<details>
<summary>SDF - OUTLINE</summary>
  
| TAG | TYPE | RANGE |
|-|-|-|
| sdf_outline | BOOL |
| sdf_outline_distance | REAL |
| |
| sdf_outline_colour | HEX, C_CONSTANTS, OR REAL |
| sdf_outline_colour_random | BOOL |
| sdf_outline_colour_random_red | REAL | (0 - 255) |
| sdf_outline_colour_random_green | REAL | (0 - 255) |
| sdf_outline_colour_random_blue | REAL | (0 - 255) |
| |
| sdf_outline_alpha | REAL |
| sdf_outline_rainbow | BOOL |
| sdf_outline_rainbow_speed | REAL |

</details>
<details>
<summary>SDF - GLOW</summary>
  
| TAG | TYPE | RANGE |
|-|-|-|
| sdf_glow | BOOL |
| sdf_glow_start | REAL |
| sdf_glow_end | REAL |
| |
| sdf_glow_colour | HEX, C_CONSTANTS, OR REAL |
| sdf_glow_colour_random | BOOL |
| sdf_glow_colour_random_red | REAL | (0 - 255) |
| sdf_glow_colour_random_green | REAL | (0 - 255) |
| sdf_glow_colour_random_blue | REAL | (0 - 255) |
| |
| sdf_glow_alpha | REAL |
| sdf_glow_rainbow | BOOL |
| sdf_glow_rainbow_speed | REAL |

</details>
<details>
<summary>SDF - SHADOW</summary>
  
| TAG | TYPE | RANGE |
|-|-|-|
| sdf_shadow | BOOL |
| sdf_shadow_softness | REAL |
| sdf_shadow_offset_x | REAL |
| sdf_shadow_offset_y | REAL |
| |
| sdf_shadow_colour | HEX, C_CONSTANTS, OR REAL |
| sdf_shadow_colour_random | BOOL |
| sdf_shadow_colour_random_red | REAL | (0 - 255) |
| sdf_shadow_colour_random_green | REAL | (0 - 255) |
| sdf_shadow_colour_random_blue | REAL | (0 - 255) |
| |
| sdf_shadow_alpha | REAL |
| sdf_shadow_rainbow | BOOL |
| sdf_shadow_rainbow_speed | REAL |

</details>

<details>
<summary>SOUND</summary>
  
| TAG | TYPE |
|-|-|
| sound_index         | GMAsset.sound |
| sound_priority      | REAL |
| sound_loop          | BOOL |
| |
| sound_gain          | REAL |
| sound_gain_low      | REAL |
| sound_gain_high     | REAL |
| sound_gain_random   | BOOL |
| | |
| sound_offset        | REAL |
| sound_offset_low    | REAL |
| sound_offset_high   | REAL |
| sound_offset_random | BOOL |
| | |
| sound_pitch         | REAL |
| sound_pitch_low     | REAL |
| sound_pitch_high    | REAL |
| sound_pitch_random  | BOOL |

</details>

<details>
<summary>TALKER</summary>
  
| TAG | TYPE |
|-|-|
| talker | STRING |
| talker_sprite | GMAsset.sprite |

</details>

<details>
<summary>PARTICLES</summary>
  
| TAG | TYPE |
|-|-|
| part | BOOL |
> `part` must be added to use other `part_` tags.
</details>

<details>
<summary>PARTICLES - ID (New ID required per unique collection of particle effects in an ascending order)</summary>
  
| TAG | TYPE |
|-|-|
| part_id | REAL |

</details>

<details>
<summary>PARTICLES - NUMBER (Amount of particles to create)</summary>
  
| TAG | TYPE |
|-|-|
| part_number | REAL |

</details>

<details>
<summary>PARTICLES - OFFSET X</summary>
	
| TAG | TYPE |
|-|-|
| part_offset_x | REAL |
| part_offset_x_return_speed | REAL |
	
</details>

<details>
<summary>PARTICLES - OFFSET Y</summary>
	
| TAG | TYPE |
|-|-|
| part_offset_y | REAL |
| part_offset_y_return_speed | REAL |
	
</details>

<details>
<summary>PARTICLES - FADE IN/OUT</summary>
  
| TAG | TYPE |
|-|-|
| part_fade_in | BOOL |
| part_fade_out | BOOL |
| part_fade_frames | REAL |

</details>

<details>
<summary>PARTICLES - DRAW TEXT (Enables drawing text in front of particles when changing sprite image)</summary>
  
| TAG | TYPE |
|-|-|
| part_draw_text | BOOL |

</details>

<details>
<summary>PARTICLES - SPRITE</summary>
  
| TAG | TYPE |
|-|-|
| part_sprite | BOOL |
| part_sprite_image   | GMAsset.sprite |
| part_sprite_animate | BOOL |
| part_sprite_stretch | BOOL |
| part_sprite_random  | BOOL |

</details>

<details>
<summary>PARTICLES - SIZE</summary>
  
| TAG | TYPE |
|-|-|
| part_size | BOOL |
| part_size_min    | REAL |
| part_size_max    | REAL |
| part_size_incr   | REAL |
| part_size_wiggle | REAL |
| |
| part_size_x        | BOOL |
| part_size_x_min    | REAL |
| part_size_x_max    | REAL |
| part_size_x_incr   | REAL |
| part_size_x_wiggle | REAL |
| |
| part_size_y        | BOOL |
| part_size_y_min    | REAL |
| part_size_y_max    | REAL |
| part_size_y_incr   | REAL |
| part_size_y_wiggle | REAL |

</details>

<details>
<summary>PARTICLES - SCALE</summary>
  
| TAG | TYPE |
|-|-|
| part_scale | BOOL |
| part_scale_x | REAL |
| part_scale_y | REAL |

</details>

<details>
<summary>PARTICLES - SPEED</summary>
  
| TAG | TYPE |
|-|-|
| part_speed        | BOOL |
| part_speed_min    | REAL |
| part_speed_max    | REAL |
| part_speed_incr   | REAL |
| part_speed_wiggle | REAL |

</details>

<details>
<summary>PARTICLES - DIRECTION</summary>
  
| TAG | TYPE |
|-|-|
| part_direction | BOOL |
| part_direction_min    | REAL |
| part_direction_max    | REAL |
| part_direction_increase | REAL |
| part_direction_wiggle | REAL |

</details>

<details>
<summary>PARTICLES - GRAVITY</summary>
  
| TAG | TYPE |
|-|-|
| part_gravity | BOOL |
| part_gravity_amount    | REAL |
| part_gravity_direction | REAL |

</details>

<details>
<summary>PARTICLES - ORIENTATION</summary>
  
| TAG | TYPE |
|-|-|
| part_orientation | BOOL |
| part_orientation_min      | REAL |
| part_orientation_max      | REAL |
| part_orientation_incr     | REAL |
| part_orientation_wiggle   | REAL |
| part_orientation_relative | BOOL |
|||
| part_orientation_oscillate | BOOL |
| part_orientation_oscillate_angle | REAL |
| part_orientation_oscillate_frq | REAL |
| part_orientation_oscillate_amp | REAL |
| part_orientation_oscillate_sep | REAL |

</details>

<details>
<summary>PARTICLES - COLOUR MIX</summary>
  
| TAG | TYPE |
|-|-|
| part_colour_mix | BOOL |
| part_colour_mix_1 | HEX, C_CONSTANTS, OR REAL |
| part_colour_mix_2 | HEX, C_CONSTANTS, OR REAL |

</details>

<details>
<summary>PARTICLES - COLOUR RGB</summary>
  
| TAG | TYPE | RANGE |
|-|-|-|
| part_colour_rgb | BOOL
| part_colour_rgb_r_min | REAL | (0 - 255) |
| part_colour_rgb_r_max | REAL | (0 - 255) |
| part_colour_rgb_g_min | REAL | (0 - 255) |
| part_colour_rgb_g_max | REAL | (0 - 255) |
| part_colour_rgb_b_min | REAL | (0 - 255) |
| part_colour_rgb_b_max | REAL | (0 - 255) |

</details>

<details>
<summary>PARTICLES - COLOUR HSV</summary>
  
| TAG | TYPE | RANGE |
|-|-|-|
| part_colour_hsv | BOOL
| part_colour_hsv_h_min | REAL | (0 - 255) |
| part_colour_hsv_h_max | REAL | (0 - 255) |
| part_colour_hsv_s_min | REAL | (0 - 255) |
| part_colour_hsv_s_max | REAL | (0 - 255) |
| part_colour_hsv_v_min | REAL | (0 - 255) |
| part_colour_hsv_v_max | REAL | (0 - 255) |

</details>

<details>
<summary>PARTICLES - COLOUR1</summary>
  
| TAG | TYPE |
|-|-|
| part_colour1 | HEX, C_CONSTANTS, OR REAL |

</details>

<details>
<summary>PARTICLES - COLOUR2</summary>
  
| TAG | TYPE |
|-|-|
| part_colour2 | BOOL |
| part_colour2_1 | HEX, C_CONSTANTS, OR REAL |
| part_colour2_2 | HEX, C_CONSTANTS, OR REAL |

</details>

<details>
<summary>PARTICLES - COLOUR3</summary>
  
| TAG | TYPE |
|-|-|
| part_colour3 | BOOL |
| part_colour3_1 | HEX, C_CONSTANTS, OR REAL |
| part_colour3_2 | HEX, C_CONSTANTS, OR REAL |
| part_colour3_3 | HEX, C_CONSTANTS, OR REAL |

</details>

<details>
<summary>PARTICLES - COLOUR RAINBOW</summary>
  
| TAG | TYPE |
|-|-|
| part_colour_rainbow | BOOL |
| part_colour_rainbow_speed | REAL |

</details>

<details>
<summary>PARTICLES - COLOUR RANDOM</summary>
  
| TAG | TYPE | RANGE |
|-|-|-|
| part_colour_random | BOOL | (0-255) |
| part_colour_random_red | REAL | (0-255) |
| part_colour_random_green | REAL | (0-255) |
| part_colour_random_blue | REAL | (0-255) |

</details>

<details>
<summary>PARTICLES - ALPHA1</summary>
  
| TAG | TYPE |
|-|-|
| part_alpha1 | REAL |

</details>

<details>
<summary>PARTICLES - ALPHA2</summary>
  
| TAG | TYPE |
|-|-|
| part_alpha2 | BOOL |
| part_alpha2_1 | REAL |
| part_alpha2_2 | REAL |

</details>

<details>
<summary>PARTICLES - ALPHA3</summary>
  
| TAG | TYPE |
|-|-|
| part_alpha3 | BOOL |
| part_alpha3_1 | REAL |
| part_alpha3_2 | REAL |
| part_alpha3_3 | REAL |

</details>

<details>
<summary>PARTICLES - BLEND</summary>
  
| TAG | TYPE |
|-|-|
| part_blend | BOOL |

</details>

<details>
<summary>PARTICLES - LIFE</summary>
  
| TAG | TYPE |
|-|-|
| part_life | BOOL |
| part_life_min | REAL |
| part_life_max | REAL |

</details>
<details>
<summary> PARTICLES - WAVE</summary>
  
| TAG | TYPE |
|-|-|
| part_wave_x | BOOL |
| part_wave_y | BOOL |
| part_wave_frq | REAL |
| part_wave_amp | REAL |
| part_wave_sep | REAL |
| part_wave_fade_in  | BOOL |
| part_wave_fade_out | BOOL |
| part_wave_fade_frames | REAL |

</details>

<details>
<summary>PARTICLES - PULSATE</summary>
  
| TAG | TYPE |
|-|-|
| part_pulsate_x | BOOL |
| part_pulsate_y | BOOL |
| part_pulsate_frq | REAL |
| part_pulsate_amp | REAL |
| part_pulsate_sep | REAL |
| part_pulsate_fade_in  | BOOL |
| part_pulsate_fade_out | BOOL |
| part_pulsate_fade_frames | REAL |

</details>