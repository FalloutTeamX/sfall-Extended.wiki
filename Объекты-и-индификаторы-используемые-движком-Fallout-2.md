************************************
	Items
************************************
// в движке обозначается как MISC предмет (исправляется на WEAPON в sfall)
PID_SHIV

// автоматический и бесплатный заряд
PID_SOLAR_SCORCHER

// стоимость патронов 2 за 1 атаку
PID_SUPER_CATTLE_PROD
PID_MEGA_POWER_FIST

// оружие которое имеет самый низкий приоритет для использовании AI
PID_FLARE
// используется как фонарик когда экипируется криттером
PID_ACTIVE_FLARE

// не могут быть использованы
PID_ACTIVE_DYNAMITE
PID_ACTIVE_PLASTIC_EXPLOSIVE

// Вес этих предметов делиться на 2
PID_POWERED_ARMOR
PID_HARDENED_POWER_ARMOR
PID_ADVANCED_POWER_ARMOR
PID_ADVANCED_POWER_ARMOR_MK2

// используется в AI
PID_STIMPAK
PID_SUPER_STIMPAK
PID_HEALING_POWDER

//
PID_DOCTORS_BAG
PID_PARAMEDICS_BAG
PID_FIRST_AID_KIT
PID_FIELD_MEDIC_KIT

// излечивает от зависимости JET
PID_JET_ANTIDOTE 

// используется как временный контейнер при обмене
PID_JESSE_CONTAINER

// 
PID_MOTION_SENSOR

PID_GEIGER_COUNTER
PID_ACTIVE_GEIGER_COUNTER

PID_STEALTH_BOY
PID_ACTIVE_STEALTH_BOY

// Книги
PID_FIRST_AID_BOOK
PID_SCOUT_HANDBOOK
PID_GUNS_AND_BULLETS
PID_BIG_BOOK_OF_SCIENCE
PID_DEANS_ELECTRONICS

// используется для принудительной огненной анимации смерти
PID_MOLOTOV_COCKTAIL

// используются для заправке при использовании их на автомобиле
PID_SMALL_ENERGY_CELL
PID_MICRO_FUSION_CELL

// используется в функции metarule
PID_CAR_TRUNK

// при использовании предмета он автоматически удаляется
PID_RAMIREZ_BOX_CLOSED
PID_RAIDERS_MAP
PID_CATS_PAW_ISSUE_5
PID_DERMAL_PIP_BOY_DISK
PID_SURVEY_MAP
PID_PIP_BOY_MEDICAL_ENHANCER

// ограниченное использование  химии и эффекты привыкания к ним
PID_NUKA_COLA  > GVAR_NUKA_COLA_ADDICT
PID_BUFFOUT    > GVAR_BUFF_OUT_ADDICT
PID_MENTATS    > GVAR_MENTATS_ADDICT
PID_PSYCHO     > GVAR_PSYCHO_ADDICT
PID_RADAWAY    > GVAR_RADAWAY_ADDICT
PID_BEER       > GVAR_ALCOHOL_ADDICT
PID_BOOZE      > GVAR_ALCOHOL_ADDICT
PID_JET        > GVAR_ADDICT_JET
PID_DECK_OF_TRAGIC_CARDS > GVAR_ADDICT_TRAGIC

************************************
	Scenery
************************************
// используется при осмотре(бинокль) объекта
PID_DRIVABLE_CAR

// используется для принудительной эклектической анимации смерти
PID_NS_PAIN_FIELD

// используется для автоматического обхода при построении пути движения
PID_RAD_GOO_1
PID_RAD_GOO_2
PID_RAD_GOO_3
PID_RAD_GOO_4

************************************
	Critter
************************************
PID_MALE_ENCALVE_PATROL

// используется специальная анимация входа/выхода в бой
// Исключение: может искать оружие в своем инвентаре (в то время как типы "животные" для критеров не могут этого делать)
PID_GORIS

// Не может искать(надеть) броню в своем инвентаре (по кнопке в панели управлении)
PID_MARCUS

************************************
	Глобальные переменные
************************************