# mergeTwoSortedArray
def mergeTwoSortedArray(arr1,arr2):     n1=len(arr1)     n2=len(arr2)     l=r=0     out=[]     while l&lt;n1 and r&lt;n2:         if arr1[l]&lt;=arr2[r]:    out.append(arr1[l])   l+=1    else:   out.append(arr2[r])    while r&lt;n2:    out.append(arr2[r])  r+=1  return out arr1=[1,2,5,7,11,13,25] arr2=[3,5,7,9,12,20,27,31] print(mergeTwoSortedArray(arr1,arr2))
