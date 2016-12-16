//
//  ViewController.m
//  TextFieldSample
//
//  Created by USSLPS1 on 12/10/16.
//  Copyright © 2016 USSLPS1. All rights reserved.
//

#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController
- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
}

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.userName = [[UITextField alloc] init];
    self.userName.frame = CGRectMake(30, 100, 300, 44);
    self.userName.delegate  = self;
    self.userName.placeholder = @"Email";
    self.userName.backgroundColor = [UIColor greenColor];
    self.userName.returnKeyType = UIReturnKeyNext;
    [self.view addSubview:self.userName];
    
    
    self.userPassword   = [[UITextField alloc] init];
    self.userPassword.frame = CGRectMake(30, 150, 300, 44);
    self.userPassword.delegate  = self;
    self.userPassword.placeholder = @"Password";
    self.userPassword.backgroundColor = [UIColor greenColor];
    self.userPassword.returnKeyType = UIReturnKeyDone;
    self.userPassword.secureTextEntry = YES;
    [self.view addSubview:self.userPassword];
    
    
    UIButton *button = [UIButton buttonWithType: UIButtonTypeRoundedRect];
    button.frame = CGRectMake(130, 200, 100, 18);
    [button setTitle:@"Press Me" forState:UIControlStateNormal];
    [button addTarget:self action:@selector(pressMeAction:) forControlEvents:UIControlEventTouchUpInside];
    [self.view addSubview:button];
    
    
    self.user = [[User alloc] init];
 }

- (void)pressMeAction:(UIButton*) sender {
    [self.view endEditing:YES];
    [self showAuthentication];
}

#pragma mark --
#pragma mark -- UITextField delegate

- (void)textFieldDidBeginEditing:(UITextField *)textField {
    if (textField == self.userName) {
        self.user.userName = @"";
    } else if (textField == self.userPassword) {
        self.user.userPassword = @"";
    }
}
- (void)textFieldDidEndEditing:(UITextField *)textField {
    if (textField == self.userName) {
        self.user.userName = textField.text;
    } else if (textField == self.userPassword) {
        self.user.userPassword = textField.text;
    }
}
- (BOOL)textFieldShouldReturn:(UITextField *)textField {
    if (textField == self.userName) {
        [textField resignFirstResponder];
        [self.userPassword becomeFirstResponder];
    } else if (textField == self.userPassword) {
        [textField resignFirstResponder];
        [self showAuthentication];
    }
    return YES;
}


- (void)setUserName:(NSString* )userName {
    [[NSUserDefaults standardUserDefaults] setObject:userName forKey:@"USERNAMEFOR"];
}

- (NSString* )userRetrieve {
   NSString* userName = [[NSUserDefaults standardUserDefaults] objectForKey:@"USERNAMEFOR"];
    return (userName.length > 0)? userName : @"";
}


- (void)showAuthentication {
    if (self.user.userName.length > 0 && self.user.userPassword.length > 0) {
        
        NSString* detailMessage = [NSString stringWithFormat:@"Your User Name = %@, \n and Password = %@", self.user.userName, self.user.userPassword];
        UIAlertController *alertController = [UIAlertController alertControllerWithTitle:@"Authentication Success" message:detailMessage preferredStyle:UIAlertControllerStyleAlert];
        
        UIAlertAction* ok = [UIAlertAction actionWithTitle:@"OK" style:UIAlertActionStyleDefault handler:nil];
        [alertController addAction:ok];
        
        [self presentViewController:alertController animated:YES completion:nil];
    }
}

@end
