#Dream Imagery → Visual Element Mapping

## Mood → Color Scheme

| mood value | mood | main color | secondary color | background |
|---------|------|------|------|------|
| anxious | anxiety/fear | #2D1B69 deep purple | #1A1A2E dark blue | dark gradient |
| peaceful | peaceful/beautiful | #F4D35E warm yellow | #83C5BE soft green | light gradient |
| sad | sadness/loss | #4A6FA5 gray blue | #2D3142 dark gray | cool gradient |
| surreal | fantasy/absurd | #FF006E neon pink | #8338EC electric purple | dark + neon embellishment |
| exciting | excitement/stimulation | #FF6B35 orange-red | #FFD700 gold | warm gradient |
| nostalgic | nostalgic/warmth | #DDA15E amber | #BC6C25 warm brown | soft light gradient |

## Imagery → Visual Elements

Each visual element corresponds to a drawing module in p5.js.

### Natural elements

| Image keyword | visual_element value | p5.js performance |
|-----------|-------------------|------------|
| water, sea, river, lake, swimming | water_ripple | sinusoidal ripples, spreading upward from the bottom |
| Rain | rain_drops | Thin line particles falling from above |
| Fire, burning | fire_particles | Orange-red particles flying upward |
| Wind, storm | wind_lines | Horizontal curved flow |
| Starry sky, night sky | starfield | random flashing small points of light |
| Moon | moon_glow | Round halo, slowly pulsing |
| sun, light | sun_rays | radial rays |
| forest, trees | tree_silhouettes | bottom tree silhouettes |
| Flowers, Garden | floating_petals | The shape of slowly falling petals |

### Space/Architecture

| Image keyword | visual_element value | p5.js performance |
|-----------|-------------------|------------|
| High-rise buildings, mansions, towers | building | Architectural outlines made of geometric lines |
| Room, interior | room_frame | Room frame composed of perspective lines |
| door | door_shape | central door shape outline, possibly open/closed |
| Stairs, steps | stairs | progressive step lines |
| Maze, corridor | maze_lines | Randomly generated path lines |
| Bridge | bridge_arc | Arc bridge outline |

### Action/Status

| Image keyword | visual_element value | p5.js performance |
|-----------|-------------------|------------|
| Falling, falling | falling_particles | Particles falling at accelerated speed |
| Flying, floating | rising_particles | Particles rise slowly |
| Chase, escape | speed_lines | High-speed horizontal lines |
| Trapped, enclosed | cage_lines | The enclosing lines gradually shrink |
| Lost | scattered_dots | Randomly drifting dots of light |

### Character/Creature

| Image keyword | visual_element value | p5.js performance |
|-----------|-------------------|------------|
| People, silhouette | human_silhouette | Abstract human silhouette, fade in and out |
| crowd | crowd_dots | multiple small dots gathering and scattering |
| Snake | snake_curve | S-shaped curve swimming slowly |
| cat/dog/animal | animal_shape | simple animal outline |
| Bird/flying creature | bird_flight | V-shaped silhouette across the screen |
| Fish/Water Creatures | fish_swim | Oval travels through water patterns |

### Atmosphere modification

| Image keyword | visual_element value | p5.js performance |
|-----------|-------------------|------------|
| Dark, unclear | dark_bg | Overall low brightness + blurry spots |
| Blur, hazy | blur_lights | Gaussian blurred light points |
| Flicker, unstable | flicker_effect | The overall brightness of the screen fluctuates randomly |
| Spin, dizziness | spiral_motion | Particles in spiral motion |
| Quiet, empty | minimal_space | Large area of white space + few elements |

## Mapping rules

1. Extract all identifiable images from the dream description
2. Each image corresponds to a visual_element
3. The visual_elements array can have up to 5 elements (to prevent the picture from being too cluttered)
4. Prioritize imagery related to the main plot
5. Must contain at least 1 atmosphere-modifying element
6. mood takes the strongest emotion in the dream, color_scheme corresponds to mood