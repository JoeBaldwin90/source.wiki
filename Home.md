## Source plan

	•	Charge a subscription model - two levels of pricing
	•	All users to be logged in to view images
	•	Provide all images
	•	Search tool
	•	Set categories

## Models
	▪	User: 
	⁃	name
	⁃	email
	⁃	password_digest (has_secure_password)
	⁃	subscription_plan
	⁃	is_subscription_active
	⁃	stripe_customer (string)
	⁃	stripe_subscription (string)rail

	▪	Item
	⁃	title
	⁃	description
	⁃	image (carrierwave -> string)

	▪	Category 
	⁃	title 


## Controllers
	▪	pages_controller:
	⁃	home

	▪	users_controller
	⁃	new
	⁃	create

	▪	sessions_controller
	⁃	new
	⁃	create
	⁃	destroy

	▪	items_controller
	⁃	index (with search func.)
	⁃	show

	▪	categories_controller
	⁃	index
	⁃	show

## Gems
	▪	Stripe
	▪	Carrierwave x
	▪	mini_magick x
	▪	fog_aws x
	▪	active_admin (for admins only) x
	▪	bcrypt (password encryption) x
	▪	simple_form x

## Order of features
	1.	Basic user system
	2.	Active admin 
	3.	Items model & controller
	4.	Categories area
	5.	Subscription business model
	6.	Search form
