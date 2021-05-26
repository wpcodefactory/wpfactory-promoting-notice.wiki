Arguments for the `template_variables` parameter:

| <span style="display:inline-block;width:290px">property</span> | B | 
| ------------ | ------------- |
| Coisa A | Coisa B |


Parameter | Default value | Description
------------ | ------------- | ------------
%dynamic_notice_class% | `isset( $args['woocommerce_section_id'] ) ? $args['woocommerce_section_id'] . '-notice' : ''` |  Dynamic notice class
%pro_version_title% | `__( 'Awesome plugin Pro', 'wpf-promoting-notice' )` |  Pro version title
%pro_version_url% | `'https://wpfactory.com/item/awesome-plugin/'` |  Pro version URL
%plugin_icon_url% | `'https://pluginfactory-tastystakes.netdna-ssl.com/img/site/plugin_icon.png'` |  Plugin icon URL
%plugin_icon_style% | `'width:38px;margin-right:10px;vertical-align:middle'` |  Plugin icon style
%btn_icon_class% | `wpf-pan-btn-icon dashicons-before dashicons-unlock` |  Button icon class
%btn_icon_style% | `position:relative;top:3px;margin:0 2px 0 -2px;` |  Button icon style
%btn_style% | `vertical-align:middle;display:inline-block;margin:0` |  Button style
%btn_call_to_action% | `__( 'Upgrade to Pro version', 'wpf-promoting-notice' )` |  Button call to action
%main_text% | `__( 'Disabled options can be unlocked using <a href="%pro_version_url%" target="_blank"><strong>%pro_version_title%</strong></a>', 'wpf-promoting-notice' )` |  Main text
%main_text_style% | `'vertical-align: middle;margin:0 14px 0 0;'` |  Main text style
%content_template% | `'<img class="wpf-pan-plugin-icon" src="%plugin_icon_url%"/>' . '<span class="wpf-pan-main-text">%main_text%</span>' . '<a target="_blank" class="wpf-pan-button button-primary" href="%pro_version_url%"><i class="%btn_icon_class%"></i>%btn_call_to_action%</a>'` |  Main content of the notice

You can use template variable parameters inside others as you can see in the `content_template` parameter