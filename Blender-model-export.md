Here are some notes on using [Blender](http://www.blender.org) to produce Pioneer content.

## Modeling

### Limitations

* There's no established polygon budget, but don't go crazy. It's more important to have detail levels set up correctly so you don't use a 10K mesh for something that's only visible as a dot.
* One texture per mesh. .png format. Size must be power of two (32x32, 64x64, 128x128...).

### Units

Pioneer units are meters. You can keep Blender's unit display at "None", but if you switch to "Metric", remember to keep the scale at 1.

[[/images/Units.png|alt=Blender's unit configuration]]

Blender's Coordinates are as follows: X is right, Y is forward and Z is up. This is a bit different from Pioneer where X is right, Y is up and Z is backwards. You can model in default coordinates as it is possible to change the axes when exporting.

[[/images/Coords.png|alt=Coordinates]]

=== Levels of detail ===

It is important to supply LODs for your model.

Pioneer supports four levels of detail, where LOD4 is the most detailed. LOD1 is also used as the **collision mesh**, so it should be as simple as possible but encompass the whole model.

[[/images/Lod.png|alt=Level of Detail]]

Here we have LOD1 overlapping LOD2.

=== Multiple materials ===

You can only have one material and texture per mesh. If you need multiple materials, you need to split your model into smaller parts and export them separately.

[[/images/Cockpit.png|alt=Separating the cockpit]]

Here we separate the cockpit area and export it as a new .obj so it can be given a shiny material.

== Exporting ==

Select .obj file format when exporting and use the following settings (remember to save the preset).

[[/images/Export-settings.png|alt=.OBJ Export settings]]

If you don't export normals, Pioneer will recalculate them and smoothing information will be lost.

== Using the models ==

Here is an example ship definition. This model has no animations, landing gear, lights or visible thrusters. See [[Modelling]] for more details on the script format.

<pre>
define_model('demoship', {
    info = {
        scale = 1.0,
        lod_pixels = { 10, 50, 70 },
        bounding_radius = 5,
        materials = { 'default', 'chrome' },
        tags = {'ship'},
        ship_defs = {
            {
                name='Demoship',
                forward_thrust = -30e5,
                reverse_thrust = 20e5,
                up_thrust = 8e5,
                down_thrust = -8e5,
                left_thrust = -8e5,
                right_thrust = 8e5,
                angular_thrust = 30e5,
                gun_mounts = 
                {
                    { v(0,0.539,0), v(0,0,-1) },
                },
                max_cargo = 10,
                max_missile = 2,
                max_fuelscoop = 0,
                capacity = 10,
                hull_mass = 10,
                price = 38000,
                hyperdrive_class = 1,
            }
        }
    },
    static = function(lod)
        set_material('default', .6,.65,.65,1,.5,.5,.5,50)
        set_material('chrome', .63,.7,.83,1,1.26,1.4,1.66,30)
        if lod == 1 then
            use_material('default')
            texture('checker.png')
            load_obj('demoship-lod1.obj')
        elseif lod == 2 then
            use_material('default')
            texture('checker.png')
            load_obj('demoship-lod2-body.obj')
            use_material('chrome')
            texture(nil)
            load_obj('demoship-lod2-cockpit.obj')
        else
            use_material('default')
            texture('checker.png')
            load_obj('demoship-lod3-body.obj')
            use_material('chrome')
            texture(nil)
            load_obj('demoship-lod3-cockpit.obj')
        end
    end
})
</pre>
