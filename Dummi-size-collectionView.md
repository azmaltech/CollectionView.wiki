   func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize {
    
    if let statusText = self.arrObject[indexPath.row].answer {
        
                        let rect = NSString(string: statusText).boundingRect(with: CGSize(width: view.frame.width, height: 1000), options: NSStringDrawingOptions.usesFontLeading.union(NSStringDrawingOptions.usesLineFragmentOrigin), attributes: [NSFontAttributeName: UIFont.systemFont(ofSize: ConversationSize.width / 30)], context: nil)  // take font size from collectionViewCell textView font size
        
                        let knownHeight: CGFloat = view.frame.width / 7  // together all collectionViewCell height size
        
                        return CGSize(width: view.frame.width, height: rect.height + knownHeight + 10)
                    }
        
                     return CGSize(width: view.frame.width, height: 200)
       }
  
 
    override func viewWillTransition(to size: CGSize, with coordinator: UIViewControllerTransitionCoordinator) {
        
        super.viewWillTransition(to: size, with: coordinator)
        collectionView?.collectionViewLayout.invalidateLayout()
    }