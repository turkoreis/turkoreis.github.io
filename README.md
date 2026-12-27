import bpy, random

# DİKKAT: Sahnedeki tüm objeleri siler. Yeni (boş) bir dosyada çalıştır.
if bpy.context.object and bpy.context.object.mode != 'OBJECT':
    bpy.ops.object.mode_set(mode='OBJECT')
for o in list(bpy.data.objects):
    bpy.data.objects.remove(o, do_unlink=True)

# ad: (pürüzlülük, metaliklik, kabartma ölçeği, kabartma gücü)
PBR = {"asfalt": (0.75, 0.0, 25, 0.5), "cizgi": (0.5, 0.0, 0, 0),
       "cim": (0.95, 0.0, 6, 0.8), "lastik": (0.85, 0.0, 30, 0.2),
       "sari": (0.25, 0.8, 0, 0), "kirmizi": (0.25, 0.8, 0, 0)}

def mat(name, rgb):
    rough, metal, scale, power = PBR[name]
    m = bpy.data.materials.new(name)
    m.diffuse_color = (*rgb, 1)
    m.use_nodes = True
    t = m.node_tree
    p = t.nodes["Principled BSDF"]
    p.inputs["Base Color"].default_value = (*rgb, 1)
    p.inputs["Roughness"].default_value = rough
    p.inputs["Metallic"].default_value = metal
    if metal:  # araba boyasına vernik katmanı
        for n in ("Coat Weight", "Clearcoat"):
            if n in p.inputs:
                p.inputs[n].default_value = 1.0
    if scale:
        co = t.nodes.new("ShaderNodeNewGeometry")
        noise = t.nodes.new("ShaderNodeTexNoise")
        noise.inputs["Scale"].default_value = scale
        bump = t.nodes.new("ShaderNodeBump")
        bump.inputs["Strength"].default_value = power
        bump.inputs["Distance"].default_value = 0.1
        t.links.new(co.outputs["Position"], noise.inputs["Vector"])
        t.links.new(noise.outputs["Fac"], bump.inputs["Height"])
        t.links.new(bump.outputs["Normal"], p.inputs["Normal"])
    return m

def box(size, loc, m, parent=None, bevel=0.0):
    bpy.ops.mesh.primitive_cube_add(size=1)
    o = bpy.context.object
    o.scale = size
    bpy.ops.object.transform_apply(location=False, rotation=False, scale=True)
    o.location = loc
    o.data.materials.append(m)
    if bevel:
        b = o.modifiers.new("Bevel", 'BEVEL')
        b.width, b.segments = bevel, 3
    o.parent = parent
    return o

asfalt = mat("asfalt", (0.03, 0.035, 0.05))
cizgi = mat("cizgi", (0.8, 0.8, 0.8))
cim = mat("cim", (0.02, 0.15, 0.05))
siyah = mat("lastik", (0.005, 0.005, 0.005))
sari = mat("sari", (1.0, 0.55, 0.02))
kirmizi = mat("kirmizi", (0.7, 0.02, 0.03))

def car(name, m):
    root = bpy.data.objects.new(name, None)
    bpy.context.collection.objects.link(root)
    box((2, 4, 0.6), (0, 0, 0.7), m, root, 0.2)
    box((1.7, 2, 0.7), (0, -0.2, 1.3), m, root, 0.3)
    for x in (-1.05, 1.05):
        for y in (-1.3, 1.3):
            bpy.ops.mesh.primitive_cylinder_add(radius=0.45, depth=0.35,
                location=(x, y, 0.45), rotation=(0, 1.5708, 0))
            w = bpy.context.object
            w.data.materials.append(siyah)
            w.parent = root
    return root

box((12, 200, 0.1), (0, 80, -0.05), asfalt)
stripes = [box((0.15, 3, 0.02), (x, i * 8, 0.02), cizgi)
           for i in range(22) for x in (-2, 2)]

# Displacement ile engebeli arazi
tex = bpy.data.textures.new("tepe", 'CLOUDS')
tex.noise_scale = 7
for x in (-27, 27):
    bpy.ops.mesh.primitive_grid_add(x_subdivisions=60, y_subdivisions=200,
                                    size=40, location=(x, 80, -0.3))
    g = bpy.context.object
    g.scale.y = 5
    bpy.ops.object.transform_apply(location=False, rotation=False, scale=True)
    g.data.materials.append(cim)
    d = g.modifiers.new("Displace", 'DISPLACE')
    d.texture, d.strength, d.mid_level = tex, 6, 0.3

me = car("oyuncu", sari)
traffic = [car(f"trafik{i}", kirmizi) for i in range(5)]

cam = bpy.data.objects.new("kamera", bpy.data.cameras.new("kamera"))
bpy.context.collection.objects.link(cam)
cam.location, cam.rotation_euler = (0, -13, 6), (1.3, 0, 0)
cam.data.lens = 32
bpy.context.scene.camera = cam
sun = bpy.data.objects.new("gunes", bpy.data.lights.new("gunes", 'SUN'))
bpy.context.collection.objects.link(sun)
sun.data.energy, sun.rotation_euler = 3, (0.6, 0.4, 0)

world = bpy.data.worlds.new("gok")
world.use_nodes = True
bg = world.node_tree.nodes["Background"]
bg.inputs["Color"].default_value = (0.25, 0.4, 0.7, 1)
bg.inputs["Strength"].default_value = 0.8
bpy.context.scene.world = world

# --- Color grading: teal & orange ---
vs = bpy.context.scene.view_settings
vs.view_transform = 'Standard'
vs.exposure = 0.1
vs.use_curve_mapping = True
cm = vs.curve_mapping
cm.initialize()

def egri(kanal, golge, isik):  # 0=kırmızı, 1=yeşil, 2=mavi, 3=hepsi
    n = cm.curves[kanal].points
    n.new(0.25, golge)
    n.new(0.75, isik)

egri(0, 0.18, 0.85)   # gölgede kırmızı az, aydınlıkta çok
egri(1, 0.26, 0.75)
egri(2, 0.34, 0.66)   # gölgede mavi çok, aydınlıkta az
egri(3, 0.20, 0.80)   # hafif S eğrisi: kontrast
cm.update()

def reset():
    me.location.x = 0
    for i, c in enumerate(traffic):
        c.location = (random.choice((-4, 0, 4)), 40 + i * 30, 0)

class CarGame(bpy.types.Operator):
    bl_idname = "wm.car_game"
    bl_label = "Araba Oyunu"

    def invoke(self, context, event):
        reset()
        self.keys, self.speed = set(), 0.5
        wm = context.window_manager
        self.timer = wm.event_timer_add(1 / 60, window=context.window)
        wm.modal_handler_add(self)
        return {'RUNNING_MODAL'}

    def modal(self, context, event):
        if event.type == 'ESC':
            context.window_manager.event_timer_remove(self.timer)
            return {'FINISHED'}
        if event.type in {'LEFT_ARROW', 'RIGHT_ARROW', 'UP_ARROW', 'DOWN_ARROW'}:
            if event.value == 'PRESS':
                self.keys.add(event.type)
            elif event.value == 'RELEASE':
                self.keys.discard(event.type)
        elif event.type == 'TIMER':
            k = self.keys
            self.speed += 0.008 if 'UP_ARROW' in k else -0.015 if 'DOWN_ARROW' in k else 0
            self.speed = max(0.25, min(1.4, self.speed))
            turn = ('RIGHT_ARROW' in k) - ('LEFT_ARROW' in k)
            me.location.x = max(-4.8, min(4.8, me.location.x + turn * 0.18))
            me.rotation_euler.z = -turn * 0.12
            cam.location.x = me.location.x * 0.7
            for s in stripes:
                s.location.y -= self.speed
                if s.location.y < -16:
                    s.location.y += 176
            for c in traffic:
                c.location.y -= self.speed * 0.7
                if c.location.y < -15:
                    c.location = (random.choice((-4, 0, 4)), c.location.y + 150, 0)
                if abs(c.location.y) < 3.9 and abs(c.location.x - me.location.x) < 2:
                    self.report({'WARNING'}, "Kaza! Yeniden başlıyor.")
                    self.speed = 0.5
                    reset()
        return {'RUNNING_MODAL'}

bpy.utils.register_class(CarGame)

for area in bpy.context.screen.areas:
    if area.type == 'VIEW_3D':
        area.spaces.active.region_3d.view_perspective = 'CAMERA'
        area.spaces.active.shading.type = 'RENDERED'

bpy.ops.wm.car_game('INVOKE_DEFAULT')
