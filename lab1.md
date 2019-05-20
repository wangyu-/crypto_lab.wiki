# 密码学第一次实验

## 实验结果
### 最后一个密文的解密结果
```
The secret message is: When using a stream cipher, never use the key more than once
```
### 密钥
```
66396e89c9dbd8cc9874352acd6395102eafce78aa7fed28a07f6bc98d29c50b69b0339a19f8aa401a9c6d708f80c066c763fef0123148cdd8e802d05ba98777335daefcecd59c433a6b268b60bf4ef03c9a61
```
### 其他十条密文的解密结果
```
We can factor the number 15 with quantum computers. We can also factor the number 1#
Euler would probably enjoy that now his theorem becomes a corner stone of crypto - #
The nice thing about Keeyloq is now we cryptographers can drive a lot of fancy cars#
The ciphertext produced by a weak encryption algorithm looks as good as ciphertext #
You don't want to buy a set of car keys from a guy who specializes in stealing cars#
There are two types of cryptography - that which will keep secrets safe from your l#
There are two types of cyptography: one that allows the Government to use brute for#
We can see the point where the chip is unhappy if a wrong bit is sent and consumes #
A (private-key)  encryption scheme states 3 algorithms, namely a procedure for gene#
 The Concise OxfordDictionary (2006) deﬁnes crypto as the art of  writing o r sol#
The secret message is: When using a stream cipher, never use the key more than once#
```
注：倒数第二行中的deﬁnes中的ﬁ是个非ascii码字符，占用3个char的编码，实际显示出来是1个char的宽度，所以看起来像是少了2列。
## 实验原理

* 1.容易看出，本次实验，11条密文的每一列是独立的，每列密文的加密过程不依赖其他列。 所以可以取出每一列，单独破解，每一列一共11个char。

* 2.每一列的密钥的长度是一个char，8个bit，有0~255共256个值，所以可以枚举密钥。

* 3.对于上述256个密钥，哪个是真正的密钥呢？ 不妨先假设原文是英文文本(如果解密后不对再更换假设)，明文里出现得最多的是大小写字母和空格，其次是数字和标点，再其次是特殊符号；不太可能出现的是不可打印字符，最不可能出现的是非ascii码字符。基于这样的一个假设，我们可以对256个密钥解密出的明文进行打分，分数最高的就是最可能的密钥。

* 4.用上述密钥解密得到原文。 

* 5.对每一列都做上述操作，最后得到完整的原文。

* 6.最后根据11条原文是否通顺、单词是否有错字，做适当调整。可以得到更准确的原文。

## 关键代码分析

### 枚举密钥，并对每个密钥打分
```
    vector<result_t> result_list;
    for(int i=0;i<=255;i++)
    {
        result_t result;
        long weight=0;
        u8 key=u8(i);
        for(int j=0;j<msg_num;j++)
        {
            string & text=vs[j];
            //weight+=cal_weight(text[index]^key);
            result.all+=text[index]^key;
        }
        result.weight=cal_weight(result.all);
        result.c=target[index]^key;
        result.key=key;
        result_list.push_back(result);
    }
```
### 打分规则
```
long cal_weight(string &s)
{
    int cnt_space=0;
    int cnt_low=0;
    int cnt_up=0;
    int cnt_digit=0;
    int cnt_printable=0;
    int cnt_non_printable=0;
    int cnt_invaild=0;
    for(int i=0;i<s.length();i++)
    {
        u8 c=s[i];
        if(c==' ') cnt_space++;
        else if(c>='a'&&c<='z') cnt_low++;
        else if(c>='A'&&c<='Z') cnt_up++;
        else if(c>='0'&&c<='9') cnt_digit++;
        else if(is_print_able(c)) cnt_printable++;
        else if(c>127) cnt_invaild++;
        else cnt_non_printable++;
    }
    long weight= cnt_invaild*(-1000)+cnt_space*5+cnt_low*5+cnt_up*5+cnt_digit*(1)+cnt_printable*0 +cnt_non_printable*(-100);
    //if(cnt_space >msg_num/3) weight-=cnt_space*1000;
    return weight;
}
```
每遇到一个字母或空格，加5分。每遇到一个数字加0分。 遇到不可打印字符扣100分，遇到非ASCII码扣1000分。

### 对结果排序,取打分最高的topk个key,把key和对应的原文记录下来
```
    sort(result_list.begin(),result_list.end(),cmp);
    for(int i=0;i<result_list.size()&&i<top_to_show;i++)
    {
        for(int j=0;j<result_list[i].all.length();j++)
        {
                if(!is_print_able(result_list[i].all[j])) result_list[i].all[j]='*';
        }

        printf("<[%c],k:%02x,w:%ld,%s>",result_list[i].c,(u32)result_list[i].key,result_list[i].weight,result_list[i].all.c_str());
        if(is_print_able(result_list[i].c))
            final_result[i]+=result_list[i].c;
        else
            final_result[i]+='*';
    }
```

### 输出最终结果和topk候选
```
    printf("============================top results============================================\n");
    for(int i=0;i<top_to_show;i++)
        printf("%s\n",final_result[i].c_str());
```