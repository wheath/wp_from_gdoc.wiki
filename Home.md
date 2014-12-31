Welcome to the wp_from_gdoc wiki!

# Database Analysis of ACF

ACF field groups are stored in the wp_posts table:

<pre>
mysql> select * from wp_posts where ID = 114\G;
*************************** 1. row ***************************
                   ID: 114
          post_author: 1
            post_date: 2014-12-18 23:10:12
        post_date_gmt: 2014-12-18 23:10:12
         post_content: 
           post_title: Managed Load Balancing
         post_excerpt: 
          post_status: publish
       comment_status: closed
          ping_status: closed
        post_password: 
            post_name: acf_managed-load-balancing
              to_ping: 
               pinged: 
        post_modified: 2014-12-18 23:10:12
    post_modified_gmt: 2014-12-18 23:10:12
post_content_filtered: 
          post_parent: 0
                 guid: http://web1.hopone.net/?post_type=acf&#038;p=114
           menu_order: 0
            post_type: acf
       post_mime_type: 
        comment_count: 0
1 row in set (0.08 sec)

ERROR: 
No query specified
</pre>

ACF's are stored in the wp_postmeta table with foreign key post_id to the actual ACF field group:

<pre>
mysql> select * from wp_postmeta where post_id = 114\G;
*************************** 1. row ***************************
   meta_id: 1145
   post_id: 114
  meta_key: _edit_last
meta_value: 1
*************************** 2. row ***************************
   meta_id: 1146
   post_id: 114
  meta_key: field_54935e382ec8d
meta_value: a:14:{s:3:"key";s:19:"field_54935e382ec8d";s:5:"label";s:16:"Section 1 Header";s:4:"name";s:16:"section_1_header";s:4:"type";s:4:"text";s:12:"instructions";s:0:"";s:8:"required";s:1:"1";s:13:"default_value";s:0:"";s:11:"placeholder";s:0:"";s:7:"prepend";s:0:"";s:6:"append";s:0:"";s:10:"formatting";s:4:"html";s:9:"maxlength";s:0:"";s:17:"conditional_logic";a:3:{s:6:"status";s:1:"0";s:5:"rules";a:1:{i:0;a:2:{s:5:"field";s:4:"null";s:8:"operator";s:2:"==";}}s:8:"allorany";s:3:"all";}s:8:"order_no";i:0;}
*************************** 3. row ***************************
   meta_id: 1147
   post_id: 114
  meta_key: field_54935e4f2ec8e
meta_value: a:13:{s:3:"key";s:19:"field_54935e4f2ec8e";s:5:"label";s:17:"Section 1 Content";s:4:"name";s:17:"section_1_content";s:4:"type";s:8:"textarea";s:12:"instructions";s:0:"";s:8:"required";s:1:"1";s:13:"default_value";s:0:"";s:11:"placeholder";s:0:"";s:9:"maxlength";s:0:"";s:4:"rows";s:0:"";s:10:"formatting";s:4:"html";s:17:"conditional_logic";a:3:{s:6:"status";s:1:"0";s:5:"rules";a:1:{i:0;a:2:{s:5:"field";s:4:"null";s:8:"operator";s:2:"==";}}s:8:"allorany";s:3:"all";}s:8:"order_no";i:1;}
*************************** 4. row ***************************
   meta_id: 1148
   post_id: 114
  meta_key: field_54935e672ec8f
meta_value: a:14:{s:3:"key";s:19:"field_54935e672ec8f";s:5:"label";s:16:"Section 2 Header";s:4:"name";s:16:"section_2_header";s:4:"type";s:4:"text";s:12:"instructions";s:0:"";s:8:"required";s:1:"1";s:13:"default_value";s:0:"";s:11:"placeholder";s:0:"";s:7:"prepend";s:0:"";s:6:"append";s:0:"";s:10:"formatting";s:4:"html";s:9:"maxlength";s:0:"";s:17:"conditional_logic";a:3:{s:6:"status";s:1:"0";s:5:"rules";a:1:{i:0;a:2:{s:5:"field";s:4:"null";s:8:"operator";s:2:"==";}}s:8:"allorany";s:3:"all";}s:8:"order_no";i:2;}
*************************** 5. row ***************************
   meta_id: 1149
   post_id: 114
  meta_key: field_54935e872ec90
meta_value: a:13:{s:3:"key";s:19:"field_54935e872ec90";s:5:"label";s:17:"Section 2 Content";s:4:"name";s:17:"section_2_content";s:4:"type";s:8:"textarea";s:12:"instructions";s:0:"";s:8:"required";s:1:"1";s:13:"default_value";s:0:"";s:11:"placeholder";s:0:"";s:9:"maxlength";s:0:"";s:4:"rows";s:0:"";s:10:"formatting";s:4:"html";s:17:"conditional_logic";a:3:{s:6:"status";s:1:"0";s:5:"rules";a:1:{i:0;a:2:{s:5:"field";s:4:"null";s:8:"operator";s:2:"==";}}s:8:"allorany";s:3:"all";}s:8:"order_no";i:3;}
*************************** 6. row ***************************
   meta_id: 1150
   post_id: 114
  meta_key: field_54935e9e2ec91
meta_value: a:14:{s:3:"key";s:19:"field_54935e9e2ec91";s:5:"label";s:16:"Section 3 Header";s:4:"name";s:16:"section_3_header";s:4:"type";s:4:"text";s:12:"instructions";s:0:"";s:8:"required";s:1:"1";s:13:"default_value";s:0:"";s:11:"placeholder";s:0:"";s:7:"prepend";s:0:"";s:6:"append";s:0:"";s:10:"formatting";s:4:"html";s:9:"maxlength";s:0:"";s:17:"conditional_logic";a:3:{s:6:"status";s:1:"0";s:5:"rules";a:1:{i:0;a:2:{s:5:"field";s:4:"null";s:8:"operator";s:2:"==";}}s:8:"allorany";s:3:"all";}s:8:"order_no";i:4;}
*************************** 7. row ***************************
   meta_id: 1151
   post_id: 114
  meta_key: field_54935eaf2ec92
meta_value: a:13:{s:3:"key";s:19:"field_54935eaf2ec92";s:5:"label";s:17:"Section 3 Content";s:4:"name";s:17:"section_3_content";s:4:"type";s:8:"textarea";s:12:"instructions";s:0:"";s:8:"required";s:1:"1";s:13:"default_value";s:0:"";s:11:"placeholder";s:0:"";s:9:"maxlength";s:0:"";s:4:"rows";s:0:"";s:10:"formatting";s:4:"html";s:17:"conditional_logic";a:3:{s:6:"status";s:1:"0";s:5:"rules";a:1:{i:0;a:2:{s:5:"field";s:4:"null";s:8:"operator";s:2:"==";}}s:8:"allorany";s:3:"all";}s:8:"order_no";i:5;}
*************************** 8. row ***************************
   meta_id: 1152
   post_id: 114
  meta_key: rule
meta_value: a:5:{s:5:"param";s:4:"page";s:8:"operator";s:2:"==";s:5:"value";s:3:"111";s:8:"order_no";i:0;s:8:"group_no";i:0;}
*************************** 9. row ***************************
   meta_id: 1153
   post_id: 114
  meta_key: position
meta_value: normal
*************************** 10. row ***************************
   meta_id: 1154
   post_id: 114
  meta_key: layout
meta_value: default
*************************** 11. row ***************************
   meta_id: 1155
   post_id: 114
  meta_key: hide_on_screen
meta_value: a:14:{i:0;s:9:"permalink";i:1;s:11:"the_content";i:2;s:7:"excerpt";i:3;s:13:"custom_fields";i:4;s:10:"discussion";i:5;s:8:"comments";i:6;s:9:"revisions";i:7;s:4:"slug";i:8;s:6:"author";i:9;s:6:"format";i:10;s:14:"featured_image";i:11;s:10:"categories";i:12;s:4:"tags";i:13;s:15:"send-trackbacks";}
*************************** 12. row ***************************
   meta_id: 1156
   post_id: 114
  meta_key: _edit_lock
meta_value: 1420032442:1
12 rows in set (0.09 sec)

ERROR: 
No query specified
</pre>

Content of the fields is stored in the wp_postmeta table with foreign key post_id of the page it is associated with:

<pre>
mysql> select * from wp_postmeta where (meta_key = '_section_1_header' or meta_key = 'section_1_header') and post_id = 120 \G;
*************************** 1. row ***************************
   meta_id: 1192
   post_id: 120
  meta_key: _section_1_header
meta_value: field_tim
*************************** 2. row ***************************
   meta_id: 1193
   post_id: 120
  meta_key: section_1_header
meta_value: test value
2 rows in set (0.08 sec)
</pre>

Strategy to move an acf field to a different page:

1. Determine the post_id of the from and to pages (look in wp_posts table)
2. Determine the ACF field group post_id that is associated with the from and to page (look in wp_postmeta for meta_key rule for the particular page id in the conditional)
3. Use the field name and the from ACF field group post_id to the find the meta_id's of the field
4. Change the post_id of the meta_ids found in step 3 that are associated with the from acf field group to the post_id of the copy to acf field group
5. Change the post_id of the meta_ids found in step 3 that are associated with the copy from page to the post_id of the copy to page 