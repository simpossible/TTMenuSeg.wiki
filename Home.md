# TTMenuSeg

滑动渐变标题是目前UI经常使用的，TTMenuSeg 封装了进度逻辑，并可根据进度进行自定义渐变

##### TTMenuSeg的基础使用
![](https://github.com/simpossible/TTMenuSeq/raw/master/doc/gif_menu.gif)

Code:
```
    self.segs = [TTMenuSeg ttDefaultSegWithStrings:@[@"推荐",@"热门",@"最新"]];
    self.segs.frame = CGRectMake(0,0, self.view.bounds.size.width, 64);
    [self.view addSubview:self.segs];
```

#### 如何自定义menu

1. 创建item
```
    TTMenuSegItem *item = [[TTMenuSegItem alloc] init];
    item.fontName = @"PingFangSC-Semibold"; //这里是item使用的字体
    item.selectFontSize = 24; //处于选中状态的字体大小
    item.defaultFontSize = 16; //处于非选中状态的字体大小
    item.title = @"推荐"; // 标题
    item.outWidth = 300; // 这个 item 所对应的外部滚动区域的大小 - scrollview 的content page
    item.inset = UIEdgeInsetsMake(0, 6, 0, 6); //标题的左右间距 上下没有实现

```
2. 将item 组装为数组创建menuseg
```
    self.segs = [[TTMenuSeg alloc] initWithItems:@[item,item1,item2,item3]];
    self.segs.frame = CGRectMake(0,0, self.view.bounds.size.width, 64);
    [self.view addSubview:self.segs];
```

3. 设置滚动的偏移量 偏移量 与 item的 outWidth 是同一个高度
```
- (void)scrollViewDidScroll:(UIScrollView *)scrollView {
    [self.segs setOutOff:scrollView.contentOffset.x]; 
}
```