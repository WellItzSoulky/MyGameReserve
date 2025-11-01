Soul.gd
extends CharacterBody2D
var speed = 1200
var Health = 100
var fence_can = true
var current_rotation = 0
var fence_count = 0
const MAX_FENCE = 250
@onready var mus1_1 = get_node("/root/Game/Sos/SoulkyMus")
@onready var mus1_2 = get_node("/root/Game/Sos/ICLT")
signal health_delepted()

func _process(delta):
	const DAMAGE_RATE = 10
	Health -= DAMAGE_RATE * delta
	%PlayerHP.value = Health
	if Health >= 100:
		%PlayerHP.max_value = 100

func Buffed():
	speed += 50
	print("SPIDAP", speed)
	print("Персонаж получил бафф")
	Health = 100

func _physics_process(_delta):
	#управление
	var direction = Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
	#direction - направление объекта
	velocity = direction * speed
	#print("Direction: ", direction, " Velocity: ", velocity)
		#переворот спрайта по горизонтали при нажатии клавиши "->"
	if velocity.x < 0:
		$Sprite2D.flip_h = true
	else:
		$Sprite2D.flip_h = false
	
	if Input.is_action_just_pressed("Buff"):
		Buffed()
	move_and_slide()
	if Input.is_action_just_pressed("Mus1"):
		mus1_2.stop()
		mus1_1.play()
	if Input.is_action_just_pressed("mus2"):
		mus1_1.stop()
		mus1_2.play()
	#проверка касания с вргаом,система здоровья и система смерти
	if Health <= 0:
		print("ПАЗДРАВЛЯЮ! ВЫ ПРАДУЛИ,ДЕДУЛЯ!/(or/или) YOU LOSE!")
		health_delepted.emit()

func _input(_event):
	if Input.is_action_pressed("Rotation"): # R или СКМ
		current_rotation += 45
	if current_rotation >= 360:
		current_rotation = 0
	if Input.is_action_pressed("Place"):
		var fence = preload("res://Fence.tscn").instantiate()
		fence.add_to_group("temp_objects")
		fence_count += 1
		get_parent().add_child(fence)
		fence.global_position = get_global_mouse_position()
		fence_can = false
		fence.rotation_degrees = current_rotation # Применяем поворот
		$Timer.start(1.0)
	if fence_count >= MAX_FENCE:
		cleanup()


func cleanup():
	get_tree().call_group("temp_objects", "queue_free")
	fence_count = 0

func _on_timer_timeout():
	fence_can = true
------------------------------------------------------------------------------------
BulletBuff.gd
extends Area2D

func _on_body_entered(body):
	print("ЗАШЁЛ КТО ТА?")
	if body.has_method("Buffed"):
		print("проверка #1")
		body.Buffed()
		print("проверка 2#")
		queue_free()
--------------------------------------------------------------------------------------
enemy.gd
extends CharacterBody2D

signal enemy_killed()
@onready var taked_damage = %EnemyTakeDamage
var EnemDamage = 10
var hp = 100
var Sos
@onready var schyte = get_node("/root/Game/Sos/Schyte")
#время на нахождение игрока кодом
func _ready():
	Sos = get_tree().get_first_node_in_group("Sos") 
 #движение и бафф
func _physics_process(_delta):
	var direction = global_position.direction_to(Sos.global_position)
	velocity = direction * 300.0
	move_and_slide()

func take_damage():
	if not taked_damage.playing:
		taked_damage.play()
	hp -= schyte.damage
	%enemyprog.value = hp
	if hp <= 0:
		enemy_killed.emit()
		queue_free()
--------------------------------------------------------------------------
bullet2.gd
extends Area2D

var SPEED = 200

func _physics_process(delta):
	var direction = Vector2.RIGHT.rotated(rotation)
	var mouse_position = get_global_mouse_position()
	look_at(mouse_position)
	position += direction * SPEED * delta
	if Input.is_action_just_pressed("Buff"):
		Buffed()
	if Input.is_action_just_pressed("DeBuff"):
		DeBuffed()

func Buffed():
	%BulletMouseSprite.scale *= 1.05
	%BulletMouseColl.scale *= 1.05
	SPEED += 20
	if SPEED >= 1200:
		SPEED -= 20
	if %BulletMouseColl.scale and %BulletMouseSprite.scale.x >= 500:
		%BulletMouseColl.scale.x = 5
		%BulletMouseSprite.scale.x = 5
	if %BulletMouseColl.scale.y and %BulletMouseSprite.scale.y >= 500:
		%BulletMouseColl.scale.y = 5
		%BulletMouseSprite.scale.y = 5 #NICKEL
func DeBuffed():
	%BulletMouseSprite.scale /= 1.05
	%BulletMouseColl.scale /= 1.05
	SPEED -= 20
	if SPEED <= 10:
		SPEED += 20
--------------------------------------------------------------------------------------------------------
Game.gd
extends Node2D

func spawn_mob():
	var new_mob = preload("res://Ahaahnt.tscn").instantiate()
	%MobspawnFollow.progress_ratio = randf()
	new_mob.global_position = %MobspawnFollow.global_position
	add_child(new_mob)

func spawn_buff():
	var new_buff = preload("res://BodyBuff.tscn").instantiate()
	%MobspawnFollow.progress_ratio = randf()
	new_buff.global_position = %MobspawnFollow.global_position  
	add_child(new_buff)


func _on_timer_timeout():
	spawn_mob()
	spawn_buff()


func _on_sos_health_delepted():
	%PRAIGRAL.visible = true
	get_tree().paused = true
------------------------------------------------------------------------------
pistaletiki.gd
extends Area2D

var Bullets_count = 0

func _physics_process(delta):
	var mouse_position = get_global_mouse_position()
	look_at(mouse_position)
	if Input.is_action_just_pressed("shoot"):
		shoot()

func shoot():
	const BULLET = preload("res://bullet.tscn")
	var new_bullet = BULLET.instantiate()
	new_bullet.global_position = %ShootingPoint.global_position
	new_bullet.look_at(get_global_mouse_position())  # Пуля сама повернётся к цели
	get_tree().current_scene.add_child(new_bullet)
	new_bullet.add_to_group("temp_obj")
	Bullets_count += 1
	if Bullets_count == 5:
		clean()

func clean():
	get_tree().call_group("temp_obj", "queue_free")
	Bullets_count = 0
-------------------------------------------------------------------------------------------------------
Bulletakd.gd
extends Area2D

var travyla_distance = 0
var SPEED = 800
var RANGE = 2800

func _physics_process(delta):
	var direction = Vector2.RIGHT.rotated(rotation)
	position += direction * SPEED * delta
	if Input.is_action_just_pressed("Buff"):
		Buffed()
	travyla_distance += SPEED * delta
	if travyla_distance > RANGE:
		queue_free()

func Buffed():
	SPEED -= 50
	print("Speed Up")
	RANGE += 99
	print("Range Up")
	%BulletSprite.scale *= 1.1
	print("Я БОЛЬШЕ СТАЛ!")
	%BulletColl.scale *= 1.1
	print("Я БОЛЬШЕ СТАЛ!")
#NYE HE HE

func _on_enemy_entered(body):
	if body.has_method("take_damage"):
		body.take_damage()
	queue_free()
-------------------------------------------------------------------------------------
schyte.gd
extends Area2D
var is_atack = false
var at_rot_speed = 500
var damage = 25

func _physics_process(_delta):
	var mouse_pos = get_global_mouse_position()
	look_at(mouse_pos)
	if Input.is_action_just_pressed("SchyteAtk"):
		is_atack = true
	if Input.is_action_just_pressed("Buff"):
		damage += 5
	if Input.is_action_just_pressed("DeBuff"):
		damage -= 5

func _on_schyte_entered(body):
	if body.has_method("take_damage"):
		body.take_damage()
