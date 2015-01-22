

wp post create --post_title='Test ACF Field Group' --post_status=publish --post_type=page --post_template=template-testacf.php

wp acf field_group create  --post_title='Test ACF Field Group' --post_status='future' --page_id=120
wp acf field create  --field_type='text' --field_label='Section 1 Header' --field_order_no=0 --field_group_id=116 --field_value='Test Value'

wp acf field move  --field_label='Section 1 Header' --field_order_no=0 --field_from_group_id=116 --field_to_group_id=119

wp post meta set 1183 post_id 119

wp post delete 111 --force

wp post delete 102 --force //remove page
wp post delete 105 --force //remove acf group

wp post create --post_status=publish --post_type=page --post_title='Managed Services Page Link' 

wp post meta set <page id> _wp_page_template template-genericacf.php

wp --require=/Users/mike/work/wp_from_gdoc/yaacf.php yaacf field_group create  --post_title='Managed Services Page Link' --post_status='publish' --page_id=<page id from above command>

wp --require=/Users/mike/work/wp_from_gdoc/yaacf.php yaacf field create  --field_json_file='/Users/mike/work/wp_from_gdoc/acf_info.json' --field_group_id=<fgrpid from above> 

wp --require=/Users/mike/work/wp_from_gdoc/yaacf.php yaacf field_group fixdblserializeall //need to research more why this is needed

#adding a menu
wp menu create "DATACENTERS"

wp menu item add-post datacenters $pageid

wp menu item add-custom datacenters 'Seattle, WA (SEA2)' /data-centers#sea2

wp widget list hopone-default-sidebar
wp widget list hopone-default-left-sidebar
