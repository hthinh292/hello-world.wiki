14  C20.sol
 @@ -135,10 +135,8 @@ hợp đồng C20 là StandardToken {
          / / hoặc lệnh controlWallet là tuân thủ hoặc giao dịch đến từ fundWallet		          / / hoặc lệnh controlWallet là tuân thủ hoặc giao dịch đến từ fundWallet
          currentPrice.numerator = newNumerator;		          currentPrice.numerator = newNumerator;
          / / bản đồ thời gian để giá mới (nếu không phải trong ICO)		          / / bản đồ thời gian để giá mới (nếu không phải trong ICO)
 - if (block.number <fundingStartBlock || block.number> fundingEndBlock) {		 + giá [previousUpdateTime] = currentPrice;
 - giá [previousUpdateTime] = currentPrice;		 + previousUpdateTime = bây giờ;
 - previousUpdateTime = bây giờ;		
 -}		
          UpdateUpdate (newNumerator, currentPrice.denominator);		          UpdateUpdate (newNumerator, currentPrice.denominator);
      }		      }
  		  
 @@ -209,12 +207,13 @@ hợp đồng C20 là StandardToken {
          Mua (msg.sender, người tham gia, msg.value, tokensToBuy);		          Mua (msg.sender, người tham gia, msg.value, tokensToBuy);
      }		      }
  		  
 + / / thời gian dựa trên blocknumbers, giả sử một blocktime của 30s
      hàm icoDenominatorPrice () trả về hằng số công cộng (uint256) {		      hàm icoDenominatorPrice () trả về hằng số công cộng (uint256) {
 - uint256 icoDuration = safeSub ( bây giờ, previousUpdateTime );		 + uint256 icoDuration = safeSub ( block.number, fundingStartBlock );
          mẫu số uint256;		          mẫu số uint256;
 - if (icoDuration < 24 giờ ) {		 + if (icoDuration < 2880 ) { // #blocks = 24 * 60 * 60/30 = 2880
              return currentPrice.denominator;		              return currentPrice.denominator;
 -} khác if (icoDuration < 4 tuần ) {		 +} khác if (icoDuration < 80640 ) { // #blocks = 4 * 7 * 24 * 60 * 60/30 = 80640
              mẫu số = safeMul (currentPrice.denominator, 105) / 100;		              mẫu số = safeMul (currentPrice.denominator, 105) / 100;
              mẫu số trở lại;		              mẫu số trở lại;
          } else {		          } else {
 @@ -329,6 +328,7 @@ hợp đồng C20 là StandardToken {
  		  
      / / chức năng dự phòng		      / / chức năng dự phòng
      chức năng () phải trả {		      chức năng () phải trả {
 + yêu cầu (tx.origin == msg.sender);
          buyTo (msg.sender);		          buyTo (msg.sender);
      }		      }
  		  
Lượt xem  
15  C20Vesting.sol
 @@ -48,12 +48,6 @@
            ERC20Token = Token (_token);		            ERC20Token = Token (_token);
        }		        }
  		  
 - function updateToken (địa chỉ tokenAddressInput) bên ngoài {		
 - yêu cầu (tokenAddressInput! = địa chỉ (0));		
 - yêu cầu (msg.sender == thụ hưởng);		
 - ERC20Token = Token (tokenAddressInput);		
 -}		
 -		
        thay đổi chức năngBeneficiary (địa chỉ newBeneficiary) external {		        thay đổi chức năngBeneficiary (địa chỉ newBeneficiary) external {
            yêu cầu (newBeneficiary! = address (0));		            yêu cầu (newBeneficiary! = address (0));
            yêu cầu (msg.sender == thụ hưởng);		            yêu cầu (msg.sender == thụ hưởng);
 @@ -123,4 +117,13 @@
            ERC20Token.transfer (người thụ hưởng, số dư); // gửi 25% số lần phát hành đội		            ERC20Token.transfer (người thụ hưởng, số dư); // gửi 25% số lần phát hành đội
        }		        }
  		  
 + function claimOtherTokens (địa chỉ _token) external {
 + yêu cầu (msg.sender == thụ hưởng);
 + yêu cầu (_token! = địa chỉ (0));
 + Token token = Token (_token);
 + yêu cầu (token! = ERC20Token);
 + uint256 balance = token.balanceOf (this);
 + token.transfer (người thụ hưởng, số dư);
 +}
 +
     }		     }
 Khóa cuộc trò chuyện 0 nhận xét về cam kết 5bd6f1e