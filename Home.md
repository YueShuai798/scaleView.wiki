Welcome to the scaleView wiki!
- (void)viewDidLoad {
    self.iconView =[[UIImageView alloc]initWithImage:[UIImage imageNamed:@"timg"]];
    [self.view addSubview:self.iconView];
    self.iconView.frame =self.view.bounds;
    self.iconView.userInteractionEnabled =YES;
    
//创建，只有该一种创建方式，遵守代理实现对手势的监听，如果需要修改窗体的属性可查看头文件
    IDScaleView *scaleView =[IDScaleView scaleViewWithScaleFrame:self.iconView.frame showFrame:CGRectMake(100, 100, 200, 400)];
    _scaleView =scaleView;
    [self.iconView addSubview:scaleView];
    scaleView.delegate =self;

}
#pragma mark-IDScaleViewDelegate
- (void)showViewDidBeginDraging:(IDShowView *)showView withShowFrame:(CGRect)frame{
    NSLog(@"开始");
}
- (void)showViewDidDraging:(IDShowView *)showView withShowFrame:(CGRect)frame{
    NSLog(@"拖动");
}
- (void)showViewDidEndDraging:(IDShowView *)showView withShowFrame:(CGRect)frame{
    NSLog(@"结束");
}
