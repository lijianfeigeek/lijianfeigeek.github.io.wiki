![iOS 技术栈](http://7xraw1.com1.z0.glb.clouddn.com/2017032765221iOS技术栈.png)
![2016110473551iOS-Advanced.png](http://7xraw1.com1.z0.glb.clouddn.com/2016110473551iOS-Advanced.png)
![2016110481824屏幕快照 2016-08-11 下午8.51.26.png](http://7xraw1.com1.z0.glb.clouddn.com/2016110481824%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202016-08-11%20%E4%B8%8B%E5%8D%888.51.26.png)
![2017011026751whyiosre.png](http://7xraw1.com1.z0.glb.clouddn.com/2017011026751whyiosre.png)
![2016121490422iPhone_CoreCpu.jpg](http://7xraw1.com1.z0.glb.clouddn.com/2016121490422iPhone_CoreCpu.jpg)

> 就我个人经验来说，纯主观：黑灰产虽然来钱，但容易给人的心理造成影响，潜移默化地让人养成占小便宜、耍小聪明的习惯。一旦养成这种小家子气的习惯，就很难有 大 头脑、大 心脏来做 大 气的 大 事了。



# LLDB 常用命令
## 基本命令
* po (print object) 输出对象。
* p （print）用于输出基本类型。
* expr (expression)可以在调试时动态执行指定表达式，并将结果打印出来。常用于在调试过程中修改变量的值。
* call call即是调用的意思。
    ```
    call NSLog(@"%@", @"yang")
    ```
* bt 打印调用堆栈，加all可打印所有thread的堆栈。如果要打印所以线程堆栈信息，使用:bt all即可。
* fr v -R 命令来打印出变量的未加工过时的信息
* image:常用来寻找栈地址对应代码位置
    ```
    image lookup --address 0x0000000104c25550
    ```

## 变种 
* po [[UIWindow keyWindow] recursiveDescription]。

# 工具
* [garnett/DLIntrospection: Simple NSObject-category wrapper for <objc/runtime.h>](https://github.com/garnett/DLIntrospection)
* [949478479/LXIntrospection: ヾ(o◕∀◕)ﾉ 这是一个简单的 NSObject 分类，改进完善自 garnett/DLIntrospection，可以查看类中的方法、实例变量、属性、协议等等，并做了格式化和类型解析处理。](https://github.com/949478479/LXIntrospection)
* [KJCracks/swift-dump: Generate readable Swift code from binaries](https://github.com/KJCracks/swift-dump)
* ["Swift support" for class-dump | 0xBBC](https://blog.0xbbc.com/2015/04/swift-support-for-class-dump/)
* [libimobiledevice/libimobiledevice: A cross-platform protocol library to communicate with iOS devices](https://github.com/libimobiledevice/libimobiledevice)
* [KJCracks/yololib: dylib injector for mach-o binaries](https://github.com/KJCracks/yololib)
* [DanTheMan827/ios-app-signer: This is an app for OS X that can (re)sign apps and bundle them into ipa files that are ready to be installed on an iOS device.](https://github.com/DanTheMan827/ios-app-signer)

## 二进制注入
- [Tyilo/insert_dylib: Command line utility for inserting a dylib load command into a Mach-O binary](https://github.com/Tyilo/insert_dylib)
- [KJCracks/yololib: dylib injector for mach-o binaries](https://github.com/KJCracks/yololib)

# idevicesyslog &&  deviceinstaller
```
brew install libimobiledevice
brew install usbmuxd
brew install ideviceinstaller
```
## 应用相关
### 1. 安装应用
```
ideviceinstaller -i xxx.ipa
```
### 2. 卸载应用（真机）
```
ideviceinstaller -U <bundleId>
```

### 3. 获取应用唯一标识
```
$ unzip xxx.ipa
$ cd Payload/xxx.app
$ defaults read `pwd`/Info CFBundleIdentifier
com.test
```
### 4. 从源码构建应用安装包
iOS 真机
```
$ cd /source-folder/
$ PROJECT=<your-project-name>
$ xcodebuild clean -project $PROJECT.xcodeproj -configuration Debug -alltargets
$ xcodebuild archive -project $PROJECT.xcodeproj -scheme $PROJECT -archivePath $PROJECT.xcarchive
# 注意，末尾的 exportProvisioningProfile 参数值是在 Xcode 的 Performance->Accounts->Apple ID->View Details 窗口的下半部分看到的名称。如 iOS Team Provisioning Profile: chj.ToDoList
$ xcodebuild -exportArchive -archivePath $PROJECT.xcarchive -exportPath $PROJECT -exportFormat ipa -exportProvisioningProfile "your provision profile"
# build 完的 ipa 包直接就放在当前目录
```
## 设备相关
### 1. 查看设备中的应用列表
```
$ ideviceinstaller [-u <device-udid>] -l
Total: 46 apps
com.xiaojukeji.didi - 滴滴出行 4.1.5.0
com.tencent.mqq - QQ 6.0.0.424
...
```
### 2. 获取真机实时日志(iOS 10 暂时无效)
```
idevicesyslog [-u <device-udid>]
```

### 3. 获取当前连接的设备列表
```
# 注意：这里列出的设备包括模拟器及 mac 电脑本身
$ instruments -s devices
```
### 4. 手机的udid
```
idevice_id -l
```

# libtool
静态库 ~ .o 的zip包
```
libtool -static my_math.o my_util.o -o my_math.a
```

# lipo
将 多个 架构的 .a 和成一个
 
# Clang
* LLVM -Low Level Vitual Machine 编译器后端
* Clang /克朗/ - C Language Family Frontend for LLVM - c语言系列的编译器前端
* lldb 调试器

## Three-Phase 编译器架构
![2016110420904three-phase.png](http://7xraw1.com1.z0.glb.clouddn.com/2016110420904three-phase.png)

M(Language) x N(Target) = M * N Compilers

## Clang/Swift -LLVM 编译器架构
![2016110429278Clang:Swift-LLVM.png](http://7xraw1.com1.z0.glb.clouddn.com/2016110429278Clang:Swift-LLVM.png)
***
![201611044929Clang:Swift-LLVM.2png.png](http://7xraw1.com1.z0.glb.clouddn.com/201611044929Clang:Swift-LLVM.2png.png)
***
![2016110427345Clang-LLVM.png](http://7xraw1.com1.z0.glb.clouddn.com/2016110427345Clang-LLVM.png)
***
## CodeGen - IR 代码生成
* CodeGen 负责将语法树从顶之下遍历，翻译成LLVM IR ；
* LLVM IR 是 Frontend 的输出，也是LLVM Backend 的输入，前后端的桥接语言；
* 与Objective-C Runtime 桥接；



# 编译指令
* `_attribute__((objc_ownership(weak)))`，__weak在编译前被编译器替换的结果
* `__attribute__((visibility("hidden")))`
* `__attribute__((always_inline))`属性来强制编译时内联展开函数
* `__attribute__((objc_subclassing_restricted)) `不可被继承的类
    ```
    __attribute__((objc_subclassing_restricted))
    @interface Eunuch : NSObject
    @end
    @interface Child : Eunuch // <--- Compile Error
    @end
    ```
* `__attribute__((objc_requires_super))`aka: NS_REQUIRES_SUPER，标志子类继承这个方法时需要调用 super，否则给出编译警告
    ```
    @interface Father : NSObject
    - (void)hailHydra __attribute__((objc_requires_super));
    @end
    @implementation Father
    - (void)hailHydra {
        NSLog(@"hail hydra!");
    }
    @end
    @interface Son : Father
    @end
    @implementation Son
    - (void)hailHydra {
    } // <--- Warning missing [super hailHydra]
    @end
    ```
* `__attribute__((constructor))` 和 `__attribute__((destructor))` 顾名思义，构造器和析构器，加上这两个属性的函数会在分别在可执行文件（或 shared library）load 和 unload 时被调用，可以理解为在 main() 函数调用前和 return 后执行：
    ```
    __attribute__((constructor))
    static void beforeMain(void) {
        NSLog(@"beforeMain");
    }
    __attribute__((destructor))
    static void afterMain(void) {
        NSLog(@"afterMain");
    }
    int main(int argc, const char * argv[]) {
        NSLog(@"main");
        return 0;
    }
    
    // Console:
    // "beforeMain" -> "main" -> "afterMain"
    ```
    * constructor 和 +load 都是在 main 函数执行前调用，但 +load 比 constructor 更加早一丢丢，因为 dyld（动态链接器，程序的最初起点）在加载 image（可以理解成 Mach-O 文件）时会先通知 objc runtime 去加载其中所有的类，每加载一个类时，它的 +load 随之调用，全部加载完成后，dyld 才会调用这个 image 中所有的 constructor 方法。
    * 所以 constructor 是一个干坏事的绝佳时机：
        1. 所有 Class 都已经加载完成
        2. main 函数还未执行
        3. 无需像 +load 还得挂载在一个 Class 中
    * 若有多个 constructor 且想控制优先级的话，可以写成` __attribute__((constructor(101)))`，里面的数字越小优先级越高，1 ~ 100 为系统保留。
* objc_runtime_name,用于 @interface 或 @protocol，将类或协议的名字在编译时指定成另一个;
    ```
    __attribute__((objc_runtime_name("SarkGay")))
    @interface Sark : NSObject
    @end
    
    NSLog(@"%@", NSStringFromClass([Sark class])); // "SarkGay"
    ```
    所有直接使用这个类名的地方都会被替换（唯一要注意的是这时用反射就不对了），最简单粗暴的用处就是去做个类名混淆：
    ```
    __attribute__((objc_runtime_name("40ea43d7629d01e4b8d6289a132482d0dd5df4fa")))
    @interface SecretClass : NSObject
    @end
    ```
* __attribute__((cleanup(...)))，用于修饰一个变量，在它的作用域结束时可以自动执行一个指定的方法：
    ```
    // 指定一个cleanup方法，注意入参是所修饰变量的地址，类型要一样
    // 对于指向objc对象的指针(id *)，如果不强制声明__strong默认是__autoreleasing，造成类型不匹配
    static void stringCleanUp(__strong NSString **string) {
        NSLog(@"%@", *string);
    }
    // 在某个方法中：
    {
        __strong NSString *string __attribute__((cleanup(stringCleanUp))) = @"sunnyxx";
    } // 当运行到这个作用域结束时，自动调用stringCleanUp
    ```
    所谓作用域结束，包括大括号结束、return、goto、break、exception等各种情况。
当然，可以修饰的变量不止NSString，自定义Class或基本类型都是可以的：
    ```
    // 自定义的Class
    static void sarkCleanUp(__strong Sark **sark) {
        NSLog(@"%@", *sark);
    }
    __strong Sark *sark __attribute__((cleanup(sarkCleanUp))) = [Sark new];
    // 基本类型
    static void intCleanUp(NSInteger *integer) {
        NSLog(@"%d", *integer);
    }
    NSInteger integer __attribute__((cleanup(intCleanUp))) = 1;
    ```
    假如一个作用域内有若干个cleanup的变量，他们的调用顺序是先入后出的栈式顺序；
而且，cleanup是先于这个对象的dealloc调用的。
    既然__attribute__((cleanup(...)))可以用来修饰变量，block当然也是其中之一，写一个block的cleanup函数非常有趣：
    ```
    // void(^block)(void)的指针是void(^*block)(void)
    static void blockCleanUp(__strong void(^*block)(void)) {
        (*block)();
    }
    ```
    于是在一个作用域里声明一个block：
    ```
    {
       // 加了个`unused`的attribute用来消除`unused variable`的warning
        __strong void(^block)(void) __attribute__((cleanup(blockCleanUp), unused)) = ^{
            NSLog(@"I'm dying...");
        };
    } // 这里输出"I'm dying..."
    ```

    Reactive Cocoa中神奇的@onExit方法，其实正是上面的写法，简单定义个宏：
    ```
    #define onExit\
    __strong void(^block)(void) __attribute__((cleanup(blockCleanUp), unused)) = ^
    ```
    用这个宏就能将一段写在前面的代码最后执行：
    ```
    {
        onExit {
            NSLog(@"yo");
        };
    } // Log "yo"
    ```
    这样的写法可以将成对出现的代码写在一起，比如说一个lock：
    ```
    NSRecursiveLock *aLock = [[NSRecursiveLock alloc] init];
    [aLock lock];
    // 这里
    //     有
    //        100多万行
    [aLock unlock]; // 看到这儿的时候早忘了和哪个lock对应着了
    ```
    用了onExit之后，代码更集中了：
    ```
    NSRecursiveLock *aLock = [[NSRecursiveLock alloc] init];
    [aLock lock];
    onExit {
        [aLock unlock]; // 妈妈再也不用担心我忘写后半段了
    };
    // 这里
    //    爱多少行
    //           就多少行
    ```

# 查看包含哪些架构
```
> file WeChat.app/WeChat
WeChat.app/WeChat: Mach-O universal binary with 2 architectures
WeChat.app/WeChat (for architecture armv7): Mach-O executable arm
WeChat.app/WeChat (for architecture arm64): Mach-O 64-bit executable
```
# 判断app是否被加密
otool可以输出app的load commands，然后通过查看cryptid这个标志位来判断app是否被加密。1代表加密了，0代表被解密了：
```
> otool -l WeChat.app/WeChat | grep -B 2 crypt
          cmd LC_ENCRYPTION_INFO
      cmdsize 20
     cryptoff 16384
    cryptsize 40534016
      cryptid 0
--
          cmd LC_ENCRYPTION_INFO_64
      cmdsize 24
     cryptoff 16384
    cryptsize 43663360
      cryptid 0
```

![](http://7xraw1.com1.z0.glb.clouddn.com/201703272100%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-03-22%20%E4%B8%8B%E5%8D%886.12.11.png)