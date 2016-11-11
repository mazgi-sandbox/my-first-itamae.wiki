## 実行順

https://github.com/itamae-kitchen/itamae/blob/0d548655aa9528bd1335ecb3b4a6880d7d6ad4ea/lib/itamae/resource/base.rb#L178-L207

1. pre_action
1. set_current_attributes
1. show_differences
1. action_xxx

## どうなると `changed` なのか

https://github.com/itamae-kitchen/itamae/blob/0d548655aa9528bd1335ecb3b4a6880d7d6ad4ea/lib/itamae/resource/base.rb#L226-L232